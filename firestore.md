# Firestore

### 1. A write fails because one field is `undefined`

**What you see:** saving works for most records and throws on a few.

**What it is:** Firestore refuses `undefined` as a value. Optional fields in TypeScript are the usual source.

**Fix:** write `phone: data.phone ?? null`, or leave the key out.

**Basis:** seen in our project.

### 2. A "not deleted" filter hides every older record

**What you see:** you add `where('deletedAt', '==', null)` and a feature quietly stops finding things. No error.

**What it is:** the filter matches documents where the field exists and is null. Documents that never had the field are skipped. Ours emptied a list that new records were matched against, so every incoming item was filed as brand new.

**Fix:** write `deletedAt: null` at every place that creates the record, and backfill the old ones, before you add the filter. If you can't, filter in code with `!doc.data().deletedAt`, which treats missing and null the same.

**Basis:** seen in our project.

### 3. A sorted list leaves documents out

**What you see:** the count on the page is lower than the count in the collection.

**What it is:** `orderBy('updatedAt')` returns only the documents that have `updatedAt`.

**Fix:** make sure every writer sets the field you sort on.

**Basis:** [documented](https://firebase.google.com/docs/firestore/query-data/order-limit-data).

### 4. After a data migration, rows open the wrong record

**What you see:** clicking a row gives "permission denied" or a different record, but only for migrated data.

**What it is:** this common line lets the stored data overwrite the real ID:

```ts
const order = { id: doc.id, ...doc.data() };   // a stored "id" field wins
```

In an object literal the last key wins. The line is harmless until a migration leaves an old `id` field inside the document.

**Fix:** put the real ID last.

```ts
const order = { ...doc.data(), id: doc.id };
```

**Basis:** how JavaScript works. It took us five sessions or more to find.

### 5. Creates and updates work, but every delete is refused

**What you see:** `permission-denied` on delete, from a rule that looks right.

**What it is:** one rule covers `create, update, delete` and checks `request.resource.data`. A delete has no incoming document, so the check fails.

**Fix:** give delete its own line.

```text
allow create, update: if isMember()
  && request.resource.data.keys().hasOnly(['title', 'updatedAt']);
allow delete: if isMember();
```

**Basis:** seen in our project. The docs say only that `request.resource` is [present on write requests](https://firebase.google.com/docs/reference/rules/rules.firestore.Request).

### 6. A signed-in user with the right role gets `permission-denied` on a new record

**What you see:** it looks like an access problem, so you go and check roles.

**What it is:** the rule requires a field with `hasAll([...])` and the write left it out. Rules return the same error for a missing field as for a missing permission.

**Fix:** read the rule and compare its field list with what you send. Put every required field in the TypeScript type, so the compiler catches the next one.

**Basis:** seen in our project.

### 7. After moving a collection, every row shows up twice

**What you see:** duplicate rows, and React warning about two children with the same key.

**What it is:** `collectionGroup('orders')` reads every collection with that name. Partway through a move, that means the old copy and the new one.

**Fix:** work in this order. Copy the data. Point every reader at the new location. Remove the old copies. Switch to the collection group query last. We switched too early, and then locked the old location while one page still read from it, so that page broke too.

**Basis:** seen in our project.

### 8. Deleted records come back, or leave children behind

**What you see:** you reset the data and some of it survives.

**What it is:** deleting a document does not delete its subcollections. A reset script that knows only the top-level collections also misses nested copies.

**Fix:** delete subcollections explicitly. Make reset scripts sweep the whole collection group, then count what is left.

**Basis:** [documented](https://firebase.google.com/docs/firestore/manage-data/delete-data) for subcollections.

### 9. A collection group query can't find a document by its ID

**What you see:** `where(documentId(), '==', 'abc123')` throws on a collection group.

**What it is:** it needs the full path, such as `customers/x/orders/abc123`, not the last part.

**Fix:** store the ID in an ordinary field as well, and query that.

**Basis:** seen in our project.

### 10. A vector is rejected above 2048 dimensions

**What you see:** `Vectors must be at most 2048 dimensions`, when writing the record or when creating the index.

**What it is:** a hard limit. Several embedding models produce 3072 by default.

**Fix:** ask the model for 2048 or fewer with `outputDimensionality`. If you need all 3072, store a plain array of numbers and compare in your own code, which is fine for a few thousand records.

**Basis:** [documented](https://firebase.google.com/docs/firestore/vector-search).

### 11. Similarity scores are missing or look wrong

**What you see:** a vector search returns results in order but with no score, or scores above 1.

**What it is:** two things. You only get a number if you ask for it with `distanceResultField`. And the number is a distance: for `COSINE` it runs from 0 (same) to 2 (opposite).

**Fix:**

```ts
const snap = await ref.findNearest({
  vectorField: 'embedding',
  queryVector: FieldValue.vector(query),
  limit: 10,
  distanceMeasure: 'COSINE',
  distanceResultField: 'distance',
}).get();

const similarity = 1 - snap.docs[0].get('distance');
```

**Basis:** the range and the field are [documented](https://firebase.google.com/docs/firestore/vector-search). The last line is ordinary arithmetic, not a Firestore feature.

### 12. A function that only compares records runs out of memory

**What you see:** a job that worked for months starts dying as the collection grows.

**What it is:** it loads whole documents to read one small field, and each document now carries large vectors.

**Fix:** ask for the fields you compare: `.select('contentHash', 'updatedAt')`. Ours went from crashing to about 25 MB.

**Basis:** seen in our project.

### 13. Long extracted text never gets saved

**What you see:** the parent record says "done" and the text is empty.

**What it is:** a document can't be larger than 1 MiB. The text from a long PDF can pass that, and our code had swallowed the error.

**Fix:** cap what goes into Firestore, put the full text in Cloud Storage, and record that it was cut.

**Basis:** the size limit is [documented](https://firebase.google.com/docs/firestore/quotas). The rest is from our project.

### 14. A record is saved somewhere you didn't expect

**What you see:** you use outside text as an ID. `notes.doc('note/42')` throws an error about the path, and `notes.doc('a/b/c')` saves without complaint where you won't find it.

**What it is:** a slash in an ID is read as a path. The second example creates a document named `c` in a nested collection named `b`.

**Fix:** replace slashes before using text as an ID, and keep the original in a field.

**Basis:** tested with the Node.js library.

### 15. A date is `null` for a moment after saving

**What you see:** the page flickers or crashes right after a save, then is fine.

**What it is:** `serverTimestamp()` has no value on your side until the server answers.

**Fix:** read with `doc.data({ serverTimestamps: 'estimate' })`, or let the page handle null.

**Basis:** seen in our project.

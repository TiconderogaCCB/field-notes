# Cloud Functions and Cloud Run

### 16. Every browser job starts and none of them finish

**What you see:** one job works. Seven at once all time out, with a "starting" line in the log for each and nothing after.

**What it is:** a second-generation function can take 80 requests in one instance by default. Seven headless browsers opened inside one container and starved each other.

**Fix:** set `concurrency: 1` on any function that opens a browser, and use `maxInstances` to control how many run side by side.

**Basis:** the default is [documented](https://firebase.google.com/docs/functions/manage-functions). It applies to functions with at least one full CPU.

### 17. Two deploys at the same time fail in two different ways

**What you see:** `429 Quota exceeded` for mutation requests, then `Container Healthcheck failed` with a CPU quota message.

**What it is:** both deploys share one project's limits. The first limit clears in a minute or two. The second waits for old versions to shut down, which can take much longer.

**Fix:** run one deploy at a time. A background deploy that prints nothing is probably still running, so check before you start another. Retrying at once makes it worse.

**Basis:** seen in our project.

### 18. A deploy is refused because a secret "overlaps" a plain variable

**What you see:** `Secret environment variable overlaps non secret environment variable`.

**What it is:** the same name is in `functions/.env` and in `defineSecret()`.

**Fix:** take it out of `.env` and keep the secret.

**Basis:** seen in our project.

### 19. Files you kept out of git are still uploaded with your functions

**What you see:** nothing. Folders you meant to keep on your machine can end up in the deploy package.

**What it is:** the Firebase CLI decides what to package from the `ignore` list in `firebase.json`. In our case `.gitignore` made no difference.

**Fix:** list private folders in both places, and keep the default entries when you add your own. Then check the real thing: deploy once, download the source archive from the project's storage bucket, and read the file names.

**Basis:** the ignore list is [documented](https://firebase.google.com/docs/cli). The `.gitignore` half is what we found in the archive.

### 20. Deploying from a clean checkout removes your settings

**What you see:** the deploy succeeds, and features that depend on plain environment variables stop working.

**What it is:** `functions/.env` is kept out of git, so a fresh checkout doesn't have it. The functions you deploy from there go out without those variables. Secrets are not affected.

**Fix:** copy `.env` into the checkout first, and compare it with what production has now:

```text
gcloud functions describe NAME --format="value(serviceConfig.environmentVariables)"
```

**Basis:** seen in our project, before the deploy ran.

### 21. A valid token is rejected because of one capital letter

**What you see:** the header is there and your code says it isn't.

**What it is:** the code checks `startsWith('Bearer ')`, and the header arrived at our service as `bearer`. The scheme name is not case-sensitive, so both are valid.

**Fix:** compare in lower case.

**Basis:** seen in our project on Cloud Run.

### 22. Checking a token inside a private Cloud Run service always fails

**What you see:** Cloud Run lets the request in, then your own verification rejects the same token.

**What it is:** when the service requires authentication, Cloud Run checks the token first and removes its signature before passing it on. There is nothing left to verify.

**Fix:** let Cloud Run do the checking. Read the claims from the same header it verified, and compare the email with your own list. **This is safe only while the service requires authentication.** If someone later makes the service public, anyone can forge that token, so leave a comment in the code that says so.

**Basis:** seen in our project. Google [documents](https://docs.cloud.google.com/run/docs/authenticating/service-to-service) signature removal for the `X-Serverless-Authorization` header.

### 23. The browser says it failed while the function is still working

**What you see:** an error after a little over a minute, and then the result appears anyway.

**What it is:** `httpsCallable` gives up after 70 seconds, whatever timeout the function has.

**Fix:** `httpsCallable(functions, 'name', { timeout: 540_000 })`.

**Basis:** [documented](https://firebase.google.com/docs/reference/js/functions.httpscallableoptions).

### 24. `request.auth` is undefined in an HTTP function

**What you see:** your sign-in check rejects everyone.

**What it is:** only `onCall` functions get `request.auth`. An `onRequest` function is a plain web address.

**Fix:** use `onCall`, or read the token from the header and verify it with the Admin SDK.

**Basis:** seen in our project.

### 25. The emulator runs yesterday's code

**What you see:** you change the code and nothing changes.

**What it is:** the emulator runs the compiled JavaScript, and you edited the TypeScript.

**Fix:** build before you serve, or leave the compiler running in watch mode.

**Basis:** seen in our project.

### 26. An item is skipped for good after a crash

**What you see:** one item in a few hundred was never processed, and nothing recorded a failure.

**What it is:** the worker marks an item as claimed, then crashes. The next run sees the claim and skips it for good.

**Fix:** clear a claim only when the item has really finished or really failed. Treat an old claim with no result as a crash, put it in one failure queue, and retry a fixed number of times. Give every outside call its own timeout, so one slow call can't use up the whole run.

**Basis:** seen in our project.

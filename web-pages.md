# Next.js, React and the page itself

### 35. Your own PDF won't load inside your own page

**What you see:** an empty frame that says "refused to connect". It looks like a storage or CORS problem.

**What it is:** your site sends `X-Frame-Options: DENY` on every address, including the one that serves the PDF.

**Fix:** send `SAMEORIGIN` for that one address and keep `DENY` for the rest.

**Basis:** seen in our project.

### 36. Audio from Firebase Storage never plays

**What you see:** the player appears and stays silent.

**What it is:** the Content Security Policy has no `media-src`, so audio and video fall back to `default-src 'self'` and are blocked.

**Fix:** `media-src 'self' https://storage.googleapis.com https://firebasestorage.googleapis.com`.

**Basis:** seen in our project.

### 37. Sign-in fails against the Firebase emulator

**What you see:** `auth/network-request-failed` with a demo project.

**What it is:** two problems, one behind the other. App Check had already started against the real service before the emulator was connected. Once that was fixed, the Content Security Policy blocked the local addresses.

**Fix:** connect the emulators right after `initializeApp()`, and skip App Check when you use them. In development, add the emulator addresses to `connect-src`, both `http://` and `ws://`. Then restart the dev server. Ours did not pick up header changes while running.

**Basis:** seen in our project.

### 38. Deploying a newer Next.js app to Firebase Hosting fails on Windows

**What you see:** one error after another: a dependency conflict, then a refused symbolic link, then a timeout, then pages that fail at random.

**What it is:** we moved to Next.js 16 and kept the older Hosting integration. Each fix uncovered the next problem. The last one had no answer on Windows: the small build lost packages it needed, and the full build was too big to finish.

**Fix:** move to Firebase App Hosting, which builds on Linux. Google now [recommends it](https://github.com/firebase/firebase-tools/blob/main/src/frameworks/docs/nextjs.md) and has closed the older route to new users.

**Basis:** the recommendation is documented. The errors are from our project.

### 39. Dates show up a day early

**What you see:** something due on the 13th says the 12th, for anyone in the United States.

**What it is:** `new Date('2026-11-13')` means midnight in UTC, which is still the evening before in every US time zone.

**Fix:** a date with no time is a calendar day, so build it from its parts:

```ts
const [y, m, d] = '2026-11-13'.split('-').map(Number);
const due = new Date(y, m - 1, d);
```

We already had code for this. It was a fallback placed after a parse that always succeeded, so it never ran.

**Basis:** how JavaScript works.

### 40. Text disappears on a dark background

**What you see:** a label is nearly black on navy, though its class says gold.

**What it is:** the class name looks like one of your colors but was never defined, so Tailwind generates nothing for it. The text takes its parent's color.

**Fix:** define the color in the config. To find others, inspect the element: if the color is inherited, the class isn't real.

**Basis:** seen in our project with Tailwind 3, which gave us no warning.

### 41. A sticky table header scrolls away

**What you see:** `position: sticky` does nothing inside a Radix scroll area.

**What it is:** Radix wraps your content in an element set to `display: table`, and sticky didn't work inside it in Chrome.

**Fix:** set that wrapper to `display: block`. It is the first child of the viewport element.

**Basis:** seen in our project.

### 42. A React warning you can't reproduce

**What you see:** "Can't perform a React state update on a component that hasn't mounted yet", now and then.

**What it is:** it appeared only when we reached the page by clicking a link inside the app, never on a fresh load. We had been testing with fresh loads for a month. The cause was TanStack Table resetting its page number during the first render.

**Fix:** set `autoResetPageIndex: false` on a table that has no pages. And reproduce a warning the way it happened, by clicking through.

**Basis:** seen in our project.

### 43. A hydration error from a button inside a button

**What you see:** a React warning, and a menu that misbehaves.

**What it is:** HTML does not allow it. Menu triggers in many component libraries are already buttons.

**Fix:** use the library's `asChild` option if it has one, or rearrange so neither sits inside the other.

**Basis:** the HTML standard.

### 44. A generated PDF crashes with `Cannot read properties of undefined (reading 'hasOwnProperty')`

**What you see:** the document component looks fine and the export fails.

**What it is:** the component was called like a function, so `@react-pdf/renderer` didn't get a React element.

**Fix:** `pdf(React.createElement(MyDocument, props))`, or the same thing in JSX.

**Basis:** seen in our project.

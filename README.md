# Field notes: Firebase, Gemini, Next.js and AI agents

63 things that went wrong while building real software with AI, and what fixed each one.

I work in construction and build software with AI coding agents. When something breaks and costs us hours, we write it down so it doesn't cost them twice. These are the notes that would help someone else, rewritten so you don't need to know our project.

They are listed by what you see when it happens, because that is all you have at the start.

## How far to trust them

They come from one project, built on Windows through 2026 with Firebase, Gemini, Next.js 15 and 16, React and Tailwind 3. Each note ends by saying what it rests on:

- **Documented** means the vendor says so, with a link.
- **Seen in our project** means it happened to us and we have no official page for it. Your version may behave differently.
- **How JavaScript works** and **the HTML standard** mean what they say.

## If you only read five

- [A check reports zero because it couldn't look](false-green.md#59-a-check-reports-zero-because-it-couldnt-look)
- [A "not deleted" filter hides every older record](firestore.md#2-a-not-deleted-filter-hides-every-older-record)
- [The wrong model has been answering for weeks](gemini.md#28-the-wrong-model-has-been-answering-for-weeks)
- [Files you kept out of git are still uploaded with your functions](cloud-functions.md#19-files-you-kept-out-of-git-are-still-uploaded-with-your-functions)
- [A reviewed commit contains edits nobody reviewed](ai-agents.md#51-a-reviewed-commit-contains-edits-nobody-reviewed)

## What you might be seeing

### [Firestore](firestore.md)

1. [A write fails because one field is `undefined`](firestore.md#1-a-write-fails-because-one-field-is-undefined)
2. [A "not deleted" filter hides every older record](firestore.md#2-a-not-deleted-filter-hides-every-older-record)
3. [A sorted list leaves documents out](firestore.md#3-a-sorted-list-leaves-documents-out)
4. [After a data migration, rows open the wrong record](firestore.md#4-after-a-data-migration-rows-open-the-wrong-record)
5. [Creates and updates work, but every delete is refused](firestore.md#5-creates-and-updates-work-but-every-delete-is-refused)
6. [A signed-in user with the right role gets `permission-denied` on a new record](firestore.md#6-a-signed-in-user-with-the-right-role-gets-permission-denied-on-a-new-record)
7. [After moving a collection, every row shows up twice](firestore.md#7-after-moving-a-collection-every-row-shows-up-twice)
8. [Deleted records come back, or leave children behind](firestore.md#8-deleted-records-come-back-or-leave-children-behind)
9. [A collection group query can't find a document by its ID](firestore.md#9-a-collection-group-query-cant-find-a-document-by-its-id)
10. [A vector is rejected above 2048 dimensions](firestore.md#10-a-vector-is-rejected-above-2048-dimensions)
11. [Similarity scores are missing or look wrong](firestore.md#11-similarity-scores-are-missing-or-look-wrong)
12. [A function that only compares records runs out of memory](firestore.md#12-a-function-that-only-compares-records-runs-out-of-memory)
13. [Long extracted text never gets saved](firestore.md#13-long-extracted-text-never-gets-saved)
14. [A record is saved somewhere you didn't expect](firestore.md#14-a-record-is-saved-somewhere-you-didnt-expect)
15. [A date is `null` for a moment after saving](firestore.md#15-a-date-is-null-for-a-moment-after-saving)

### [Cloud Functions and Cloud Run](cloud-functions.md)

16. [Every browser job starts and none of them finish](cloud-functions.md#16-every-browser-job-starts-and-none-of-them-finish)
17. [Two deploys at the same time fail in two different ways](cloud-functions.md#17-two-deploys-at-the-same-time-fail-in-two-different-ways)
18. [A deploy is refused because a secret "overlaps" a plain variable](cloud-functions.md#18-a-deploy-is-refused-because-a-secret-overlaps-a-plain-variable)
19. [Files you kept out of git are still uploaded with your functions](cloud-functions.md#19-files-you-kept-out-of-git-are-still-uploaded-with-your-functions)
20. [Deploying from a clean checkout removes your settings](cloud-functions.md#20-deploying-from-a-clean-checkout-removes-your-settings)
21. [A valid token is rejected because of one capital letter](cloud-functions.md#21-a-valid-token-is-rejected-because-of-one-capital-letter)
22. [Checking a token inside a private Cloud Run service always fails](cloud-functions.md#22-checking-a-token-inside-a-private-cloud-run-service-always-fails)
23. [The browser says it failed while the function is still working](cloud-functions.md#23-the-browser-says-it-failed-while-the-function-is-still-working)
24. [`request.auth` is undefined in an HTTP function](cloud-functions.md#24-requestauth-is-undefined-in-an-http-function)
25. [The emulator runs yesterday's code](cloud-functions.md#25-the-emulator-runs-yesterdays-code)
26. [An item is skipped for good after a crash](cloud-functions.md#26-an-item-is-skipped-for-good-after-a-crash)

### [Gemini and Vertex AI](gemini.md)

27. [A call that works with an AI Studio key fails on Vertex](gemini.md#27-a-call-that-works-with-an-ai-studio-key-fails-on-vertex)
28. [The wrong model has been answering for weeks](gemini.md#28-the-wrong-model-has-been-answering-for-weeks)
29. [A model that works on your machine doesn't exist in production](gemini.md#29-a-model-that-works-on-your-machine-doesnt-exist-in-production)
30. [A staging script runs against the production AI project](gemini.md#30-a-staging-script-runs-against-the-production-ai-project)
31. [The examples in your prompt never reach the model](gemini.md#31-the-examples-in-your-prompt-never-reach-the-model)
32. [A side-by-side test collects nothing](gemini.md#32-a-side-by-side-test-collects-nothing)
33. [Speech generation times out on a long script](gemini.md#33-speech-generation-times-out-on-a-long-script)
34. [A large embedding batch fails at 60 seconds](gemini.md#34-a-large-embedding-batch-fails-at-60-seconds)

### [Next.js, React and the page itself](web-pages.md)

35. [Your own PDF won't load inside your own page](web-pages.md#35-your-own-pdf-wont-load-inside-your-own-page)
36. [Audio from Firebase Storage never plays](web-pages.md#36-audio-from-firebase-storage-never-plays)
37. [Sign-in fails against the Firebase emulator](web-pages.md#37-sign-in-fails-against-the-firebase-emulator)
38. [Deploying a newer Next.js app to Firebase Hosting fails on Windows](web-pages.md#38-deploying-a-newer-nextjs-app-to-firebase-hosting-fails-on-windows)
39. [Dates show up a day early](web-pages.md#39-dates-show-up-a-day-early)
40. [Text disappears on a dark background](web-pages.md#40-text-disappears-on-a-dark-background)
41. [A sticky table header scrolls away](web-pages.md#41-a-sticky-table-header-scrolls-away)
42. [A React warning you can't reproduce](web-pages.md#42-a-react-warning-you-cant-reproduce)
43. [A hydration error from a button inside a button](web-pages.md#43-a-hydration-error-from-a-button-inside-a-button)
44. [A generated PDF crashes with `Cannot read properties of undefined (reading 'hasOwnProperty')`](web-pages.md#44-a-generated-pdf-crashes-with-cannot-read-properties-of-undefined-reading-hasownproperty)

### [Building on Windows, running on Linux](windows.md)

45. [It builds on your machine and fails on the server](windows.md#45-it-builds-on-your-machine-and-fails-on-the-server)
46. [A deploy command copied from the docs fails in PowerShell](windows.md#46-a-deploy-command-copied-from-the-docs-fails-in-powershell)
47. [A pattern matches nothing in a file saved on Windows](windows.md#47-a-pattern-matches-nothing-in-a-file-saved-on-windows)
48. [You changed three lines and git says you changed the whole file](windows.md#48-you-changed-three-lines-and-git-says-you-changed-the-whole-file)
49. [Backslashes go missing between your script and the file](windows.md#49-backslashes-go-missing-between-your-script-and-the-file)

### [Several AI agents in one project](ai-agents.md)

50. [Commits land on the wrong branch](ai-agents.md#50-commits-land-on-the-wrong-branch)
51. [A reviewed commit contains edits nobody reviewed](ai-agents.md#51-a-reviewed-commit-contains-edits-nobody-reviewed)
52. [A one-line commit sweeps in someone else's files](ai-agents.md#52-a-one-line-commit-sweeps-in-someone-elses-files)
53. [Your push publishes another session's unfinished work](ai-agents.md#53-your-push-publishes-another-sessions-unfinished-work)
54. [The commit you meant to release shows "cancelled" instead of passed](ai-agents.md#54-the-commit-you-meant-to-release-shows-cancelled-instead-of-passed)
55. [Browser tools refuse to start](ai-agents.md#55-browser-tools-refuse-to-start)
56. [Two sessions keep erasing each other's saved data](ai-agents.md#56-two-sessions-keep-erasing-each-others-saved-data)
57. [A secret scanner blocks a file with no secrets in it](ai-agents.md#57-a-secret-scanner-blocks-a-file-with-no-secrets-in-it)

### [Checks that say everything is fine](false-green.md)

58. [A health report is yellow every single day](false-green.md#58-a-health-report-is-yellow-every-single-day)
59. [A check reports zero because it couldn't look](false-green.md#59-a-check-reports-zero-because-it-couldnt-look)
60. [Fifty new alerts and the light stays green](false-green.md#60-fifty-new-alerts-and-the-light-stays-green)
61. [A page has been empty since the day it shipped](false-green.md#61-a-page-has-been-empty-since-the-day-it-shipped)
62. [A "have we done this already?" check never says yes](false-green.md#62-a-have-we-done-this-already-check-never-says-yes)
63. [A cleanup job reports success and changes nothing](false-green.md#63-a-cleanup-job-reports-success-and-changes-nothing)

## Using these with an AI agent

Give your agent the file for the area it is about to work in. They are plain Markdown, and the headings are symptoms, so a text search for an error message usually lands in the right place.

## Corrections

Platforms change, and some of this will go out of date. If you find something wrong, open an issue.

See also: [ComfyUI on RunPod: field notes](https://github.com/TiconderogaCCB/comfyui-runpod-field-notes) and [K9Core](https://github.com/TiconderogaCCB/K9Core), the way I keep notes like these.

MIT license.

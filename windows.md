# Building on Windows, running on Linux

### 45. It builds on your machine and fails on the server

**What you see:** `Cannot find module`, for a file you can see.

**What it is:** the import says `streamablehttp.js` and the file is `streamableHttp.js`. Windows doesn't care about capitals and Linux does.

**Fix:** match the file name exactly. Run the build on Linux in CI, so you find out before a deploy.

**Basis:** seen in our project.

### 46. A deploy command copied from the docs fails in PowerShell

**What you see:** `--only functions,firestore:rules` is read as something else, or `NAME=value command` is not recognized.

**What it is:** PowerShell treats a bare comma as a list and sets variables differently.

**Fix:**

```powershell
$env:FUNCTIONS_DISCOVERY_TIMEOUT = '60'
firebase deploy --only 'functions,firestore:rules'
```

**Basis:** seen in our project.

### 47. A pattern matches nothing in a file saved on Windows

**What you see:** a parser reads every file except some, and returns empty fields without an error.

**What it is:** Windows ends lines with `\r\n`. Split on `\n` and each line keeps a `\r` at the end. In JavaScript `.` doesn't match `\r`, so a pattern ending in `(.+)$` fails on every line.

**Fix:** split on `/\r?\n/`. Test your parser on both kinds of file, and check the values it returns, not just how many records. One of our own files came back with nothing in it for this reason.

**Basis:** how JavaScript works.

### 48. You changed three lines and git says you changed the whole file

**What you see:** hundreds of lines added and the same number removed.

**What it is:** the line endings changed. A fresh checkout on Windows may convert them, and some editors and scripts save them differently.

**Fix:** add a `.gitattributes` file that sets line endings for the project. Before each commit, run `git diff --cached --stat` and see whether the numbers fit the edit you made.

**Basis:** seen in our project.

### 49. Backslashes go missing between your script and the file

**What you see:** a pattern you wrote with `\\` arrives with one `\`, and the file won't parse.

**What it is:** the text passed through more than one layer on the way to the file, and one of them used up a backslash.

**Fix:** write files that contain backslashes with an editor or a script file, not through a shell. In patterns, `[0-9]` avoids the question. Parse the file after you write it.

**Basis:** seen in our project with Git Bash.

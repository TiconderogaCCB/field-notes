# Several AI agents in one project

We often have more than one AI coding session working in the same folder. Git was built for people who each have their own copy, so most of these come from sharing one.

If you can, give each session its own checkout with `git worktree add`. These are what happens when you don't.

### 50. Commits land on the wrong branch

**What you see:** the agent says it is on one branch and the commit message shows another.

**What it is:** the branch belongs to the folder, not to the session. Another session switched it, and nothing announces that.

**Fix:** run `git branch --show-current` before the first commit of every session, and stop if the answer is a surprise.

**Basis:** seen in our project.

### 51. A reviewed commit contains edits nobody reviewed

**What you see:** the commit has more in it than the staged changes you read.

**What it is:** `git commit -- file.ts` takes the file as it is on disk now, not as it was staged. If another session kept editing, the new edits go in too.

**Fix:** once a file is staged for review, nobody touches it until the commit is in. If `git status` shows `MM` beside a file, it has changed since it was staged.

**Basis:** [documented](https://git-scm.com/docs/git-commit).

### 52. A one-line commit sweeps in someone else's files

**What you see:** your small change goes in with a hundred files you have never seen.

**What it is:** a plain `git commit` takes everything staged, and another session had staged its work.

**Fix:** name your files: `git commit -m "message" -- path/one path/two`. Read `git diff --cached --stat` first. Don't unstage another session's work to clear the way.

**Basis:** seen in our project. A secret scanner stopped ours.

### 53. Your push publishes another session's unfinished work

**What you see:** commits you didn't write go up with yours.

**What it is:** they were already on the local branch underneath your commit, and a push sends all of them.

**Fix:** read `git log --oneline origin/main..main` before every push. If something there isn't yours, make a clean checkout of `origin/main`, put your commit on it, and push from there.

**Basis:** seen in our project.

### 54. The commit you meant to release shows "cancelled" instead of passed

**What you see:** the tests never finished on the exact version you are about to ship.

**What it is:** the workflow is set to cancel a run when a newer push arrives, and another session pushed a small documentation change.

**Fix:** once you pick a release commit, hold all pushes until its tests finish. To let running tests finish, leave `cancel-in-progress` off. A newer push can still replace a run that is waiting.

**Basis:** [documented](https://docs.github.com/en/actions/using-jobs/using-concurrency).

### 55. Browser tools refuse to start

**What you see:** `Browser is already in use`, including when you try to close it.

**What it is:** the Playwright MCP server keeps one browser profile, and another session has it open.

**Fix:** start the server with `--isolated` if sessions need browsers at the same time. Don't close every browser on the machine, because one of them belongs to somebody's work.

**Basis:** seen in our project.

### 56. Two sessions keep erasing each other's saved data

**What you see:** changes to a shared file come and go.

**What it is:** each process read the file into memory when it started and later wrote its whole copy back. The last one to save wins.

**Fix:** before saving, check whether the file has changed since you read it. If it has, read it again and apply your change to the new copy. For anything that matters, use a database.

**Basis:** seen in our project.

### 57. A secret scanner blocks a file with no secrets in it

**What you see:** the commit is refused over a line such as `key: long-descriptive-name`.

**What it is:** the scanner looks at the field name as well as the value.

**Fix:** rename the field to something like `anchor`. Don't skip the scanner. It is the same check that caught number 52.

**Basis:** seen in our project with gitleaks.

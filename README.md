# GitRepos — git repositories in Total Commander

**GitRepos** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that shows all your git repositories as one virtual folder: their state at a glance, branches, tags, GitHub releases, commits and uncommitted changes, plus a small window to commit, pull and push without leaving Total Commander. The same DLL is also a **Lister plugin** that shows `.patch` and `.diff` files in colour.

- **Finds your repositories by itself.** No list to keep up to date: it looks through your projects folder.
- **Shows the state of every repository** in columns: branch, `✓ clean` / `3 modified 1 new`, `↑2` to push, `↓3` to pull, the last commit.
- **Overview** of all repositories and of each one: history, activity, authors, file types, the most changed files.
- **Filters and Pull all**: folders for repositories that need attention, and one command that fetches (and safely fast-forwards) all of them.
- **One list of all repositories**: those on this PC with their state, and those only on GitHub (marked ☁ not cloned) with README, releases and *Clone*.
- **README** of every repository one keypress away, drawn in colour.
- **Groups, Push all, Search**: your own folders in the root, one command that pushes every repository with unsent commits, and a search through the names, commit messages, file names and file contents of all repositories.
- **Stashes, Pull requests, Issues** as folders inside a repository, and a column with the days since the last commit.
- **Branches, tags, releases** as folders, with their files, release assets and notes.
- **Patch viewer**: commits and diffs with line numbers, tinted added / removed lines and the changed words marked.
- **Commit and Push window** in the Total Commander theme (light or dark).
- **Own icons** for every kind of item.
- 32-bit and 64-bit, English / Ukrainian / Russian (follows Total Commander), only system DLLs, needs nothing but `git`.

Freeware. Version **4.7.0**. [Download](https://github.com/sergiokapone/tc-gitrepos/releases/latest)

[![Support the author](https://img.shields.io/badge/Support-monobank%20jar-ffcc00?logo=buymeacoffee&logoColor=black)](https://send.monobank.ua/jar/7EiyaxfeWZ) — GitRepos is free; if it saves you time, a small donation helps to keep it going.

![The root: every repository with branch, state and last commit; on the right the folder Need attention](screenshots/1-root.png)

---

## Contents

- [Installation](#installation)
- [What you see](#what-you-see)
  - [The root: all repositories](#the-root-all-repositories)
  - [New repository (a row of the root)](#new-repository-a-row-of-the-root)
  - [Delete a local repository (Del)](#delete-a-local-repository-del)
  - [Local: filters and Pull all](#local-filters-and-pull-all)
  - [Groups](#groups)
  - [Inside a repository](#inside-a-repository)
  - [☁ GitHub: your repositories](#-github-your-repositories)
  - [Branches and tags](#branches-and-tags)
  - [Releases (GitHub)](#releases-github)
  - [Commits and Changes](#commits-and-changes)
  - [Commit and Push window](#commit-and-push-window)
  - [Overview](#overview)
- [Patch and Markdown viewer (Lister)](#patch-and-markdown-viewer-lister)
- [Columns](#columns)
- [Keys](#keys)
- [Settings](#settings)
- [Speed](#speed)
- [Safety and privacy](#safety-and-privacy)
- [Limits](#limits)
- [Changelog](#changelog)
- [License](#license)
- [Support](#support)

---

## Installation

1. Download `GitRepos-4.7.0.zip` from the [releases page](https://github.com/sergiokapone/tc-gitrepos/releases/latest).
2. Open the zip in Total Commander (Enter on it) and confirm the installation. Total Commander copies the plugin to `plugins\wfx\GitRepos` and registers it.
3. Open **Network Neighborhood** (the "Network" button of the drive bar, or type `\\\` in the command line) and enter **Git repositories**.
4. Recommended: also install the patch viewer, `GitRepos-Lister-4.7.0.zip`, the same way. Then commits, diffs and the overviews open in colour (without it they open as plain text). Total Commander puts a new Lister plugin at the end of the list; if another viewer (for example a text or syntax viewer) takes `.patch` files first, move **GitRepos** up in *Configuration › Options › Plugins › Lister plugins (.WLX) › Configure*.

Manual installation: copy `GitRepos.wfx` and `GitRepos.wfx64` into one folder and add it under *Configuration › Options › Plugins › File system plugins (.WFX) › Add*; for the viewer add `GitRepos.wlx64` / `GitRepos.wlx` under *Lister plugins (.WLX)*.

**Requirements:** Total Commander (tested with 11.58, 64-bit; the 32-bit build is included), [Git for Windows](https://git-scm.com/download/win) (`git.exe` in `PATH`, or `Git=` in the ini). Optional: the [GitHub CLI](https://cli.github.com/) logged in (`gh auth login`), then releases of private repositories work and GitHub allows 5000 requests an hour instead of 60.

**Dependencies in short:** the plugin itself needs no libraries, runtimes or redistributables (only DLLs that every Windows has). It runs `git.exe` for everything local. The GitHub parts (the list of your repositories, issues, pull requests, releases, README, clone by link) go straight to `api.github.com` over HTTPS, so they need an internet connection and, for private repositories and a higher request limit, a login (`gh auth login`, `Token=` or `GitHubUser=`). Cloning and pushing over SSH use the SSH key that your Git is set up with, not the plugin. The plugin writes its own files next to itself: `GitRepos.ini`, `GitRepos.groups.txt` and two caches (`GitRepos.github.cache`, `GitRepos.state.cache`).

## What you see

### The root: all repositories

The root of the plugin is one list of all your repositories: the ones on this PC with their state, and the ones that are only on GitHub (marked **☁ not cloned**, see below), then the folder **Need attention** (with the number of repositories in it; inside are **With changes**, **To push**, **To pull** and **Open issues**; empty ones are not shown), **Overview** and **Pull all**. Old paths with `Local\` or `☁ GitHub\` still work.

Every git repository found in your projects folder is a folder of its own. By default GitRepos searches `<drive of Total Commander>\Projects` five levels deep; change it with `Roots=` (several folders and single repositories allowed; see [Settings](#settings)). A repository inside another repository is not searched; list it in `Roots=` by its own path.

In the settings window (tab *Repositories*) the **...** button next to *Where to look for repositories* opens one list like the "Edit environment variable" window of Windows: **Add**, **Edit**, **Browse...**, **Delete**, **Move up / Move down** (the first folder is where *Clone* puts a repository). Every row says what it is: a **folder** (searched inside, `Depth=` levels deep), a **repository** (a folder with `.git`) or *not found*, so one list holds both. **Find on a disk...**: you choose a drive or a folder, GitRepos looks for `.git` folders in it (up to 8 levels, no system folders, no `node_modules`, in the background, with a Cancel button; about a second on a disk of 30 000 folders) and adds the repositories that are not inside the listed folders yet. The search runs only when you press the button, never at start.

The icon tells the state before you read anything:

| Icon | Meaning |
|---|---|
| ![](screenshots/icons/repo.png) | clean, nothing to push |
| ![](screenshots/icons/repo_dirty.png) | uncommitted changes |
| ![](screenshots/icons/repo_ahead.png) | commits not pushed yet |

The columns show the current branch, the state (`✓ clean`, `1 modified 1 deleted 1 new ↑2`, `↓2`), the last commit message, author, origin URL and the working folder. The state of all repositories is read in the background, several at once, so the folder opens immediately and the columns fill in within a second or two.

### Open issues (inside Need attention)

So that an issue somebody opened on your repository is not missed, the folder **Need attention** has the folder **Open issues**. It lists the repositories (on this PC and the ones only on GitHub, groups do not matter) that have open **issues**, and the *Status* column says how many: `● 2 issues` (`● 1 issue  + 2 PR` when pull requests are open too; pull requests of bots are not counted as issues). Enter on a repository there opens it like anywhere else; its **Issues** folder has the issues, F3 shows the text, Enter opens the page in the browser. The folder is read from GitHub when you open it (the list of your repositories already says which ones have anything open, so only those are asked); **Ctrl+R** in it asks GitHub again. Closed or all-quiet repositories are not listed, and when nothing is open the folder says so. It needs the same GitHub access as the list of your repositories (`gh auth login`, `Token=` or `GitHubUser=`).

### Push all and Search (rows of the root)

**Push all** runs `git push` in every repository that has commits the server does not have yet (in a filter folder: only that folder's repositories; the Archive group is skipped). It first shows the list with the number of commits and asks; then a small window shows the progress (with **Cancel**), and one summary says what was pushed and what failed and why. Only a plain `git push` of the branch that has an upstream: no `--force`, no merge, nothing is created or deleted on the server. A repository the server refuses (usually it needs a pull first) stays as it was.

**Search repositories** (Enter) asks for a phrase and looks for it in all repositories of the list at once (about three seconds for ninety repositories): in the **name**, in the **commit messages** of all branches, in the **file names** and, unless `SearchContents=0`, in the **contents** of the tracked files (`git grep`). Case does not matter. The result is the folder **Search results** in the root: the same repositories as everywhere, with the same icons, columns and folders, and the *Status* column says where the phrase was found (*found: commit, contents*). Searching again replaces the result. The Archive is searched too. *Pull all* and *Push all* work inside that folder as in any filter folder. The row **Clear results** inside the folder (or **Del** on the folder *Search results*) drops the result; nothing in the repositories changes.

### New repository (a row of the root)

The row **New repository** makes a repository from a folder, or from a folder that does not exist yet, and puts it on GitHub, so you do not need a script for it. Enter opens a window:

- **Folder**: a full path. Type it, press **Browse...** (the Windows folder window, with a "Make New Folder" button), or press **Other panel** to take the folder that the other Total Commander panel shows (it must be an ordinary disk folder). A folder that does not exist is created. The name on GitHub follows the last part of the path until you type your own.
- **Visibility** (private by default), **Description**, the **Group** of the new repository in your list, and **Create**: *On GitHub and on this PC* or *Only on this PC* (just `git init` and the first commit).

Before anything happens you are asked once, and told how many files go into the first commit (what `.gitignore` leaves out is not counted), with a **warning for big files** (50 MB and more; GitHub refuses over 100 MB) and for **what looks like secrets** (`.env`, private keys, `.pem`, `.key`, `credentials.json`...). Then: `git init` (branch `main`), the first commit (an empty folder gets a `README.md`), the repository on GitHub through the API (`gh` is **not** needed: the GitHub CLI login, `Token=` with the `repo` right, or the same token as for the repository list is used), `git remote add origin`, and `git push -u origin` in a window of its own (a git login window appears as usual). The repository then appears in the list and in the chosen group; a folder outside the listed ones is added to `Roots=` in the ini (the same list as in the settings). `NewRepoSsh=1` makes the origin the SSH link instead of HTTPS.

Safe to repeat: a folder that already is a repository keeps its commits (only the origin is added and pushed), and one that already has an **origin** is left alone. Nothing is deleted or overwritten; if GitHub refuses (the name is taken, no right), everything is already prepared locally and you are told why.

**A button in Total Commander** (optional; the window above already has *Other panel*). Edit a button of the button bar: *Command* `rundll32.exe`, *Parameters* `"D:\Programs\TotalCmd\PlugIns\WFX\GitRepos\GitRepos.wfx64",GitReposNewRepo "%T"` (use your own folder; `%T` = the folder of the other panel, `%P` = of this one, `"%P%N"` = the folder under the cursor). The window opens with that folder. For 32-bit Total Commander use `GitRepos.wfx` and `C:\Windows\SysWOW64\rundll32.exe`.

### Delete a local repository (Del)

**Del** on a local repository (in the root, a group or a filter folder; TC asks its own question first) moves its **folder to the Windows Recycle Bin**, so it can be restored from there. Before that a window says what would be lost, because it exists only on this disk: **changes not committed**, **commits that are on no remote** (all of them when there is no remote), **stashes**, and the **ignored files** (builds, `.env`; they are not in git). When there is anything of the first three, the window is a warning and you must **type the name of the folder** to confirm; a repository that is fully committed and pushed gets a plain question. If git cannot be asked, it is treated as the risky case. The repository leaves the list, its entry in `Roots=` (if you had listed it there) and its group; if the shell cannot use the bin (a very big folder) it asks before deleting for good. `DeleteLocal=0` turns the feature off (Del does nothing there).

**The repository on GitHub is never touched.** After the local Del it stays in the list as **☁ not cloned** (with *Clone*). To delete it on GitHub too, use the *Danger Zone* at the bottom of the repository's **Settings** on github.com: GitHub asks for the name and your confirmation there (the plugin deliberately has no button for it; Del on that row only says so).

### Local: filters and Pull all

The folder **Need attention** in the root lists the repositories that wait for you and holds three narrower lists and **Open issues**. Each lists only the repositories that match (they open like any other repository, with the same icons and columns):

| Folder | Shows |
|---|---|
| **Need attention** | uncommitted changes, or commits to push, or commits to pull |
| **With changes** | uncommitted changes |
| **↑ To push** | commits not pushed yet |
| **↓ To pull** | new commits on the server |

**Pull all** (in Local and in every filter folder; it works on the repositories of that folder, so *To pull* updates just those) asks once, then in the background (a small window shows the progress, with **Cancel**) runs `git fetch --prune` for each repository and, only where it is safe, `git pull --ff-only`: the working folder is clean, you have nothing to push, and the server has new commits. At the end one message lists what was pulled, what has new commits but needs you (changes or commits of your own) and the errors. Nothing is merged, deleted or overwritten; press **Ctrl+R** to see the new states.

### Groups

`Groups=0` in `GitRepos.ini` (or the check box in the settings window) shows no group folders: all repositories in one flat list; the groups are kept and come back with `Groups=1`.

A long list can be sorted into **groups**: folders of your own in the root, each holding the repositories you put into it (local ones and those that are only on GitHub). A repository is in one group at most; groups do not nest.

| Key | Action |
|---|---|
| **F7** in the root | new group |
| **F6** (or drag) on a repository | move it into a group (target: the group folder in the other panel) or back to the root |
| **F6 / Shift+F6** on a group | rename the group |
| **Del** on a group | dissolve it: its repositories return to the root. Nothing is deleted, neither on disk nor on GitHub |

The group row shows how many repositories it holds. **Local** and the filter folders still list everything flat. The groups are kept in `GitRepos.groups.txt` next to the plugin (`[Group]`, then one repository per line; it can be edited by hand).

A group named **Archive** (**Архів**, **Архив**) is for repositories you no longer touch: they are not asked for their state in the background, not fetched by *AutoFetch*, skipped by *Pull all* and left out of the filter folders. Open one and everything works as before.

### Inside a repository

The first row is the **summary**: `↑2 ↓23  origin∕dev` (two commits not pushed, 23 on the server) or `in sync  origin∕dev`. F3 shows which commits are on each side and when the server was asked last. There is no row when the branch has no upstream.

**AutoFetch=15** (minutes, default 0 = off) lets the plugin run a quiet `git fetch --prune` in the background, when the root or a repository is opened, for the repositories not fetched for that long (at most 4 at the same time, never asks for a password). The arrows `↓` then are right without Pull all; a panel shows them after the next Ctrl+R or re-entering the folder.

| Item | What it is |
|---|---|
| **README.md** | the README of the repository (F3 or Enter shows it in colour with the [viewer](#patch-and-markdown-viewer-lister)); only when there is one |
| **Branches** | local and remote branches. When local branches are already merged into the main branch, the row **Delete merged branches** appears: F3 lists them, Enter asks and deletes them with `git branch -d` (the main and the active branch are never offered, branches on the server are not touched) |
| **Tags** | all tags |
| **Releases** | the GitHub releases (only for repositories whose `origin` is on GitHub) |
| **Pull requests** | the open pull requests of the GitHub repository (first 300 together with the issues); F3 shows title, author, labels, dates and the text, Enter opens the page in the browser |
| **Issues** | the open issues, the same way |
| **Actions** | the last 30 runs of GitHub Actions (GitHub Pages builds are runs too). The Status column of the folder sums up the newest run of every workflow (`✓ all passing`, `✗ failed: Build HTML`, `● running`) without making the panel wait. Inside, a run shows its result and duration; F3 = the jobs and the failed steps, Enter = its page in the browser |
| **Commits** | the last 300 commits of the current branch |
| **Stashes** | `git stash` entries (shown only when there are any): F3 = what the stash holds (`git stash show -p`), **Enter** = restore it into the working folder (`git stash apply`, asked first; the entry stays), **Del** = drop the entry (Total Commander asks first) |
| **Changes** | uncommitted files (shown only when there are any) |
| **→ Working folder** | Enter jumps to the real folder of the repository |
| **→ Repository on GitHub** | Enter opens the repository page on GitHub in the browser (only when `origin` is on GitHub) |
| **Commit and Push** | Enter opens the [commit window](#commit-and-push-window); F3 shows `git status` |
| **Overview** | F3 or Enter: the [overview](#overview) of this repository |

Every folder and row of this list can be hidden: settings window, tab **Folders** (or the `Show...=0` keys, `Issues`, `PullRequests`, `Actions`, `Overview` in `GitRepos.ini`).

Releases, issues and runs of a GitHub repository are asked in the background as soon as the repository is opened (`Prefetch=1`), so their folders open at once. Answers of the GitHub API are asked again with their ETag: when nothing changed GitHub answers *304 Not Modified*, which is faster and does not count against the rate limit. **Ctrl+R** in the root shows the local state at once and asks GitHub in the background; the panel is re-read when the list changed.

### ☁ GitHub: your repositories

The repositories that are on GitHub but not on this PC are in the same root list, marked **☁ not cloned** in the Status column (`GitHubFolder=0` hides them). The list comes from the GitHub API (the list comes from the GitHub API with your `gh auth login` or `Token=`; without a login set `GitHubUser=` and you see the public ones).

- Columns: *Branch* = the main language, *Status* = `★ stars  public / private  fork  archived  ✓ cloned`, *Subject* = the description, date = the last push. Repositories that already exist in your folders are marked `✓ cloned`.
- Inside a repository, **without cloning it**: **README.md**, **Branches** and **Tags** (Enter opens the files of that branch or tag, F3 views a file, F5 copies it out), **Releases** (assets, notes, source zip), **Commits** (F3 shows the commit as a patch, F5 saves it), **→ Repository on GitHub**, **→ Working folder** (when it is cloned) and **Clone**. All of it comes from the GitHub API (one request per folder, kept for 5 minutes); private repositories need the login.
- **Clone** asks for confirmation, then runs `git clone` in a console window into the first folder of `Roots=` (or `CloneTo=`) and takes the panel to the new folder. If the folder is already there it only goes to it.
- **F5 on Clone** clones into the folder of the other panel (after the same confirmation; the panel stays where it is).
- Without a login the folder holds one file that says why (not signed in, token rejected, rate limit, no network) and what to do (F3 shows it): install the [GitHub CLI](https://cli.github.com/) and run `gh auth login`, or set `GitHubUser=` (public repositories only, 60 requests an hour) or `Token=` in the ini. Local repositories never need a login.
- The list is kept for 5 minutes; **Ctrl+R** asks again. `HideForks=1`, `HideArchived=1`, `GitHubFolder=0` tune or remove it. By default only your own repositories are listed; `GitHubAffiliation=owner,collaborator,organization_member` adds the ones of your organisations and those you collaborate on (shown as `name (owner)`).

### Branches and tags

![Branches with upstream, ahead/behind and last commit; GitHub releases with pre-releases marked](screenshots/2-branches-releases.png)

- Local branches and remote branches (`origin∕main`; `∕` stands for `/`, which a file name cannot contain).
- The **current branch** has its own icon (a star) and `★ current` in the Status column; remote branches have a cloud icon.
- Status: `↑2` commits to push, `↓3` to pull, `✓ in sync`, or `upstream gone`. The Branch column shows the upstream.
- **Enter on a branch or tag opens its files** as they are in that commit, without checking anything out. F3 views a file, F5 copies files or whole folders out. Nothing in your working folder changes.
- **Make the branch active** (the first row inside a local or remote branch, `git switch`): asks first. When the working folder has changes (new files too), they are stashed with `git stash push -u` under the branch you leave, nothing is lost; when you come back to that branch the plugin offers to restore them (`git stash pop`; a conflict stays in the working folder and the stash is kept). A remote branch gets a local branch with the same name that tracks it. No `--force`, no `reset --hard`; if git refuses you see its message and the state stays as it was. Unresolved conflicts block the switch. After the switch **Commits** show the history of the new current branch.
- **Open by link** (a row in the root): paste `https://github.com/owner/repository` (or `owner/repository`) and the repository of anyone appears in the list as `repository (owner)` with branches, tags, releases, commits and README, no clone needed (a private one needs `gh auth login`). After adding, a window offers to go into it. Take it off the list with the **Del** key on its folder (nothing is deleted: there are no files). The links are kept in `GitRepos.ini`, section `[Opened]`.

### Releases (GitHub)

- One folder per release (tag name; the date column is the publication date); pre-releases and drafts have their own icon and are marked in the Status column with the number of assets; the *Downloads* column sums the download counts.
- Inside: every **asset** (size, date, download count; F5 downloads it with Total Commander's progress bar), **Release notes.md** (title, tag, date, author, assets, and the release text) and **Source code.zip** (the archive GitHub makes for the tag).
- Releases are cached for 10 minutes; **Ctrl+R** in the Releases folder asks GitHub again.

### Commits and Changes

![Uncommitted changes with their state; the assets of a release](screenshots/3-changes-assets.png)

- **Commits**: `2026-11-25 09-15  -  1503754.patch` (date, time, short hash; the subject, author and hash are also columns). **F3 shows the commit** (message, author, changed files and the full patch) in Lister; F5 saves it as a `.patch` file. **Enter opens the repository as it was at that commit** (like *Browse files* on GitHub): F3 views a file, F5 copies a file or the whole folder out; nothing in your working folder changes and nothing is checked out.
- **Changes**: every uncommitted file as `path.diff`, with an icon for its kind (modified, added, deleted, untracked) and the state in the Status column. **F3 shows the diff** against the last commit; **Enter opens the commit window** with this file selected.

### Commit and Push window

![The Commit and Push window, dark theme](screenshots/4-commit-dark.png)

Enter on **Commit and Push** (or on a file in **Changes**) opens a window in the colours of Total Commander (light or dark):

- **Left:** the changed files with a check box. **Checked = in the next commit** (`git add`), unchecked = not (`git restore --staged`). Click the box, press Space or double-click.
- **Merge conflicts:** a conflicted file is marked **U** and is unchecked. Nothing is committed while there are conflicts. Edit the file, then check it: that means "resolved" (the window asks first if the conflict markers are still there). **Check all** and **Uncheck all** leave conflicted files alone.
- **Right:** the coloured diff of the selected file.
- **Bottom:** the commit message; **Commit** (Ctrl+Enter) and **Commit + Push**. When no file is checked, the window offers to commit all changes. An unfinished message is kept for the repository while Total Commander runs, so closing the window does not lose it.
- **Amend / undo** (for a mistake you notice right after committing): the checked files are added to the last commit and/or its message is replaced by the text of the field. Only for a commit that is not on a remote yet, a window asks first, and the old commit stays reachable through `git reflog`. With nothing checked and an empty message the same button offers to **undo the last commit** (`git reset --soft`): its files return to the list of changes and its message to the field. After a push the button explains why it cannot be used.
- **Top:** the branch with `↑ ↓`, and **Fetch**, **Pull** and **Push**. The buttons carry the numbers (**Push ↑2**, **Pull ↓3**); when nothing is left to commit and something is not pushed, **Push** is the highlighted button and the right pane lists the commits on each side. Pull only fast-forwards (`git pull --ff-only`), so it never creates a merge commit behind your back. The first push of a new branch sets its upstream (`git push -u origin HEAD`).
- Right-click a file: open it, show it in its folder (Total Commander), copy the path, check all / uncheck all, add it to `.gitignore`.
- What git says (errors included) appears in the right pane; network commands run in the background, the window stays responsive. Esc closes, F5 refreshes; afterwards the panel shows the new state.

![The Commit and Push window, light theme](screenshots/4-commit-light.png)

**The window never deletes or reverts anything (Amend last replaces only the unpushed last commit, after a question).** There is no "discard changes" on purpose. If git needs a login for push or pull, the Git Credential Manager window appears as usual; git never waits for console input.

### Overview

Total Commander does not ask a file system plugin anything on F3 on a folder, so the root and every repository have an entry **Overview**. F3 or Enter opens it (in colour with the [patch viewer](#patch-viewer-lister), as text without it); F5 copies it as a text file.

![The overview of a repository](screenshots/6-overview-repo.png)

- **A repository:** folder, remote, GitHub page, branch and upstream (`↑ ↓`), last fetch, working tree, stash; history (commits, first and last, last 7 / 30 / 365 days, branches, tags with the latest one and the commits since, GitHub releases with downloads); commits per week for 12 weeks; authors; files by type and the size of `.git`; the most changed files of the last 300 commits; the last 15 commits.
- **The root:** how many repositories have uncommitted changes, commits to push or pull, no remote or no upstream; the ones that need attention; all of them by last commit.

![The overview of all repositories](screenshots/7-overview-root.png)

`Overview=0` in the ini removes the entries.

## Patch and Markdown viewer (Lister)

The same DLL, installed as a Lister plugin (`GitRepos-Lister-4.7.0.zip`), shows `.patch`, `.diff` and `.rej` files: what Commits and Changes give, `git format-patch` files, saved `git diff` / `git log -p` output and plain unified diffs from any tool. It also draws the overviews.

![A commit in the patch viewer, dark theme](screenshots/5-diff-dark.png)

- **Commit card:** subject, author and dates, hash, the message. A series of commits (`git log -p`, several format-patch mails) shows one card per commit.
- **File table:** status (added, modified, deleted, renamed, binary), `+added −removed` and a bar; **click a row to jump to that file**.
- **Every file** gets a banner with its status, old → new name, similarity and mode change; hunks show the **old and new line numbers**; added and removed lines are tinted, and inside a changed line **the changed words are marked** in a stronger colour.
- Keys: **]** / **[** next / previous file, **L** line numbers on/off, **W** wrap long lines, Ctrl+C / Ctrl+A, Lister's search (F7); N / P go to the next / previous file of the panel as usual. Right-click gives the same as a menu.
- Light and dark theme and the language follow Total Commander. A patch of a megabyte opens in about 0.2 s.

![The same commit, light theme](screenshots/5-diff-light.png)

### Markdown

The viewer also draws **README.md**: headings, paragraphs, lists (also task lists), quotes, fenced code blocks, tables, rules, `code`, **bold**, *italic*, ~~strike~~ and links (a click opens `http`, `https` and `mailto` links, also `[text][id]` references); images show their alt text, HTML tags are dropped. It is made to glance at a README, not to replace a full Markdown viewer.

![A README in the Markdown viewer, dark theme](screenshots/8-markdown.png)

- By default (`Markdown=1` in `[View]`) it takes only the copies Total Commander makes in its temp folder: a README opened from the plugin, or a `.md` file from an archive. Your own `.md` files still go to the viewer you use for them.
- `Markdown=2` takes every `.md` file (move **GitRepos** to the top of the Lister plugin list), `Markdown=0` turns it off.
- After updating from 1.2.x add `EXT="MD" | EXT="MARKDOWN"` to the detect string of GitRepos (*Configuration › Options › Plugins › Lister plugins › Configure*), or install the Lister zip again.

## Columns

The plugin offers these fields to Total Commander (*Configuration › Options › Custom columns*, choose the plugin **Git repositories**, or right-click the column header in the plugin):

| Field | Repository | Branch / tag | Commit | Change | Release / asset |
|---|---|---|---|---|---|
| **Branch** | current branch | upstream | | | |
| **Status** | `✓ clean`, `2 modified 1 new ↑1` | `★ current ↑2`, `✓ in sync`, `↓3` | | modified / added / deleted / untracked | `pre-release 21 assets` |
| **Commit** | short id of HEAD | short id | short id | | |
| **Subject** | last commit message | last commit message | message | path | release title / asset type |
| **Author** | author of the last commit | author of the last commit | author | | release author / uploader |
| **Remote** | origin URL | | | | release page / download URL |
| **Path** | working folder | | | | |
| **Downloads** | | | | | download count (sum for a release, per file inside it) |
| **IdleDays** | days since the last commit (a number: sort by it to find what you no longer touch) | | | | |

To see the download counts, add a column with `[=<fs>.Downloads]` to the plugin's column set (it is empty outside the *Releases* folder). For the days without a commit add `[=<fs>.IdleDays]`; it works for repositories on this PC and for those only on GitHub (days since the last push), and the number sorts, so *Archive* candidates come to the top.

In **Pull requests** and **Issues** the *Status* column holds the labels, *Subject* the title, *Author* who opened it, *Remote* the page.

The plugin also suggests a default column set (Branch, Status, Last commit, Size, Date); `DefaultColumns=0` in the ini turns that off.

## Keys

| Where | Key | Action |
|---|---|---|
| anywhere | **Alt+Enter** | open the item on GitHub (repository, branch, file, commit, release); for repositories without GitHub: go to the working folder |
| root | **Ctrl+R** | look for repositories again and re-read all states |
| root | **F7**, **F6**, **Del** | new group; move a repository into a group / rename a group; dissolve a group |
| a repository folder | **Ctrl+R** | re-read this repository |
| Releases | **Ctrl+R** | ask GitHub again |
| a file in a branch, tag, release | **F3 / F5** | view / copy out |
| README.md | **Enter / F3** | the README in Lister |
| Local, filter folders | **Enter** on *Pull all* | fetch and safe pull for the repositories of that folder |
| root, filter folders | **Enter** on *Push all* | `git push` for the repositories with unsent commits (asked first) |
| root | **Enter** on *Search repositories* | ask a phrase, search all repositories, go to *Search results* |
| Stashes | **Enter / F3 / Del** | restore (`stash apply`) / what it holds / drop |
| Pull requests, Issues | **Enter / F3** | the page in the browser / the text |
| ☁ GitHub | **Ctrl+R** | ask GitHub for the list again |
| Commits, Changes | **Enter / F3** | patch / diff in Lister (Enter on a change opens the commit window) |
| commit window | **Ctrl+Enter**, **F5**, **Esc** | commit, refresh, close |
| Overview | **Enter / F3** | the overview in Lister |
| patch viewer | **]** / **[**, **L**, **W** | next / previous file, line numbers, wrap |

## Settings

Everything works without settings. To change something, copy `GitRepos.ini.example` to `GitRepos.ini` next to the plugin:

```ini
[GitRepos]
; where to look for repositories (";"-separated, %VARIABLES% allowed): folders (searched inside) and single repositories; default: <drive of TC>\Projects
Roots=D:\Projects;E:\Work;D:\Tools\dotfiles
; how deep to look inside the folders of Roots
Depth=5
; (the old separate Repos= list still works; the settings window moves it into Roots)
; git.exe; empty = from PATH, then Program Files\Git\cmd\git.exe
Git=
; GitHub token for releases; empty = the GitHub CLI login (gh auth token) when UseGhToken=1
Token=
UseGhToken=1
; commits in the Commits folder, releases asked from GitHub
Commits=300
Releases=50
; "Source code.zip" in every release folder
SourceZip=1
; the plugin's default columns, 0 = Total Commander's usual columns
DefaultColumns=1
; "Settings" row in the root (the settings window), 0 = hide it
SettingsEntry=1
; "Working folder" opens the folder in the other panel (1) or in this one (0)
WorkFolderOtherPanel=0
; parallel git processes for the root (0 = number of CPUs, at most 8)
Threads=0
; "Overview" in the root and in every repository, 0 = no
Overview=1
; your group folders in the root ([Soft], [Kpi] ...), 0 = no folders: all repositories in one flat list (like Ctrl+B)
Groups=1
; the folder "Need attention" in the root (inside: With changes, To push, To pull, Open issues), 0 = no
Filters=1
; the row "Search repositories" also looks inside the files (git grep); 0 = names, commit messages and file names only
SearchContents=1
; folders "Issues" and "Pull requests" (open ones, read from GitHub) in a repository that has a GitHub origin and in the GitHub-only ones; 0 = no
; (PullRequests follows Issues when it is not set)
Issues=1
PullRequests=1
; folder "Actions": the last runs of GitHub Actions (GitHub Pages builds too), F3 = jobs and failed steps, Enter = the page; 0 = no
Actions=1
; releases, issues and runs are asked in the background as soon as a repository is opened, so these folders open at once; 0 = no
Prefetch=1
; which folders and rows a repository shows (0 = hidden; the settings window, tab Folders, has them as check boxes)
ShowSync=1
ShowReadme=1
ShowBranches=1
ShowTags=1
ShowReleases=1
ShowCommits=1
ShowStash=1
ShowChanges=1
ShowWorkFolder=1
ShowGitHubLink=1
ShowSite=1
ShowCommitPush=1
ShowUpdate=1
; the row "New repository": the origin of a new repository is the SSH link (git@github.com:...), 0 = the HTTPS link
NewRepoSsh=0
; Del on a local repository moves its folder to the Recycle Bin after a question that says what would be lost; 0 = Del does nothing there
DeleteLocal=1
; "☁ GitHub" folder; the user name when there is no login; hide forks / archived; where Clone puts repositories (empty = first of Roots)
AutoFetch=0
GitHubFolder=1
GitHubUser=
GitHubAffiliation=owner
HideForks=0
HideArchived=0
CloneTo=
; theme of the commit window and the patch viewer: light / dark / auto (= Total Commander)
Theme=auto
; uk / ru / en / auto (= Total Commander)
Language=auto
; 1 = write GitRepos.log next to the plugin (calls of Total Commander and their duration), for bug reports
Debug=0

[View]
; the patch viewer (these two are also switched with L and W and remembered)
LineNumbers=1
Wrap=0
FontSize=10
; Markdown: 1 = README copies in the temp folder, 2 = every .md, 0 = never
Markdown=1
``

The patch viewer reads the `GitRepos.ini` next to its own DLL (`plugins\wlx\GitRepos`); `Theme` and `Language` can go there too.

## Speed

- The list of repositories is a plain folder scan (no git started), cached for 30 seconds.
- The state of a repository is two quick git commands (`status`, `log -1`); the origin URL is read straight from `.git\config`. All repositories are done in parallel in the background; a state is kept for 30 seconds and dropped at once when git itself changes something (commit, checkout, fetch, ...).
- Lists of branches, tags, commits and changes are parsed once and reused for every icon and column.
- Typical numbers: 80 repositories with all columns in about 2 seconds in the background; opening the root again about 30 ms; 300 commits about 0.1 s. The first visit to a Releases folder waits for GitHub (about 0.5 s), then 10 minutes from the cache.
- Entering the plugin again shows the state of the last 5 minutes at once (as long as git itself has not changed) and refreshes it in the background. Changes you make outside git (editing a file) show up after the next refresh, or at once with **Ctrl+R**.

## Safety and privacy

- **Read-only, except the commit window.** Browsing never writes to a repository; `git status` runs with `--no-optional-locks`, so it never blocks your own git. The commit window only stages, unstages, commits, fetches, pulls (fast-forward only) and pushes. Nothing is deleted or reverted.
- **Network:** only `api.github.com` (release lists, your repository list, READMEs), `github.com` / `codeload.github.com` (downloads you ask for) and whatever `git fetch/pull/push` contacts. No telemetry, no update checks.
- **Token:** with `UseGhToken=1` the plugin asks the GitHub CLI for its token (`gh auth token`) and sends it only to `api.github.com`, never to the download servers; it is kept in memory only, never written anywhere.

## Limits

- Releases are GitHub only (no GitLab / Gitea yet).
- A repository nested inside another repository is not found by the scan; add it to the list in `Roots=` by its own path.
- **☁ GitHub** lists your own repositories unless `GitHubAffiliation=` says more. A repository that is not cloned shows no *Changes*, and large files come through the API one by one (a whole folder is better cloned).
- Pull requests and Issues show the open ones only (the first 300 together); a repository with Issues switched off shows one row that says so. Stashes can be restored and dropped, not created: the plugin makes them itself only when you switch a branch with changes.
- Search looks in the repositories of the list on this PC (the ones only on GitHub are not searched); a very large repository makes it slower.
- Commits shows the current branch only; the files of other branches are in **Branches**.
- Total Commander shows `∕` (U+2215) instead of `/` in branch and path names, and `꞉` instead of `:`.
- Git LFS files are shown as their pointer files inside branches and tags.

## Changelog

### 4.7.0 (2026-12-16)

- **One folder *Need attention* in the root** instead of five: it lists the repositories with changes or commits to push or pull, and holds the narrower *With changes*, *To push*, *To pull* and *Open issues*. Every folder says in the *Status* column how many repositories it holds; empty ones are not shown.
- **One word, one meaning:** *Update all* is now **Pull all**, *Update repository* is **Pull changes**, *Refresh* in the commit window is **Reload** (similar changes in Ukrainian and Russian, where the commit window and its row also got one common name).
- The main button of the settings and new repository windows is highlighted; hints and drop-down lists of the settings are in the language of the plugin.
- Fixed: in the dark theme Enter on a focused *Cancel* acted as *OK* (saved the settings or started creating a repository).

### 4.6.0 (2026-12-16)
- **Merge conflicts in the commit window:** a conflicted file is marked **U** and unchecked, nothing is committed while conflicts remain, checking the edited file means "resolved" (with a question if the markers are still in it), *Check all* / *Uncheck all* leave conflicts and the merge alone.
- Del on a repository now counts commits made on a detached HEAD and warns about linked worktrees.
- *Pull all* and AutoFetch leave the **Archive** group alone.
- Repositories with the same folder names, or in folders called like a row of the list (`local`, `Settings` ...), get their own names and open.
- Markdown: a line that starts with a link is no longer dropped; a file full of `>` no longer crashes the viewer.
- Commit window: a long list of unpushed commits is shown whole; an unfinished message survives closing the window; *Add to .gitignore* works for names with `[ ]`; Push without `origin` explains what to do.
- Clone into a folder with `%` in its path; search for text with quotes or a trailing backslash; the window of Total Commander no longer hangs as "not responding" during a search.
- Dark theme: the progress window of Search and *Update all*, the active tab *Folders* of the settings.
- Settings: number fields take only digits; the *Pull requests* check box shows what is really in effect.
- Ctrl+C in a message box copies its text; downloaded release archives older than three days are removed from `%TEMP%\GitRepos`.

### 4.5.4 (2026-12-15)
- **One list for everything:** one field *Where to look for repositories* with a **...** button instead of two. The list is like the "Edit environment variable" window of Windows (Add, Edit, Browse..., Delete, Move up / Move down); every row says what it is: a **folder** (searched inside), a **repository** (has `.git`) or *not found*. An old `Repos=` list in your ini is moved into this list when you press OK; *Clone* goes to the first folder of the list.
- **Find on a disk...:** looks for `.git` folders in a chosen drive or folder (up to 8 levels, no system folders, no `node_modules`, in the background, with a Cancel button; about a second on a disk of 30 000 folders) and adds the repositories that are not inside the listed folders yet. It runs only when you press the button.
- Buttons of the settings, the list, the commit window and the message boxes are strictly rectangular now.
- **Create / Clone / Delete use the same list:** a repository created or cloned outside the listed folders becomes a row of `Roots=`; Del takes its row away again. Rows are kept tidy (`D:\x`, no trailing `\`, no `/`), **Find on a disk** no longer adds a repository twice when the same path is written differently, and it only counts a repository as covered by a folder row when a real scan of that folder would reach it. An empty list shows the default folder, so adding one repository does not silently drop it. The list is no longer cut at 4096 characters, and you are told when it is too long to save.
- Long lists work: the field of the settings is no longer cut at 1200 / 4096 characters.

### 4.5.3 (2026-12-15)
- **Smooth buttons in the commit window:** the buttons of the "Commit and Push" window (Fetch, Pull, Push, Commit ...) are drawn with anti-aliased rounded corners, like the settings window and the message box, in the dark and the light theme.

### 4.5.2 (2026-12-14)
- **Icons tell where a repository is:** the usual folder with the red git diamond = on this PC and on GitHub (with the badges "changed" and "not pushed" as before); **grey diamond** = only on this PC (no GitHub `origin`; badge "changed" when there are uncommitted files); **blue diamond with a cloud** = only on GitHub, not cloned.

### 4.5.1 (2026-12-14)
- **Enter on an archive in a release** (zip, 7z, rar ...) opens it in the panel, like a local archive. Before, Total Commander copied it to its `_tc` folder and the system opened it in Windows Explorer. The file is downloaded to the temp folder (`%TEMP%\GitRepos`).
- **A new plugin icon** (the git diamond with a folder badge). Total Commander takes the first icon of the DLL as the icon of the plugin; the Actions icons had taken that place in 4.5.

### 4.5 (2026-12-13)
- **Actions** (a folder in every repository with a GitHub origin): the last 30 runs of GitHub Actions, GitHub Pages builds included, with an icon per result and the duration; F3 = the jobs and the failed steps, Enter = the page of the run. The Status column of the folder sums up the newest run of every workflow (`✓ all passing`, `✗ failed: Build HTML`, `● running`) without making the panel wait.
- **Delete merged branches** (a row in *Branches* when there are some): local branches already merged into the main branch; F3 lists them, Enter asks and deletes them with `git branch -d` (never the main or the active branch, never the server).
- **Tab Folders** in the settings window: every folder and row of a repository can be hidden (`Show...=0`, `Issues`, `PullRequests`, `Actions` in the ini). Pull requests and Issues are switched separately now.
- **Faster:** Ctrl+R in the root no longer waits 2-3 s for GitHub (the list comes in the background, the panel is re-read when it changed); GitHub answers are asked again with their ETag (*304 Not Modified*: faster, not counted against the rate limit); releases, issues and runs are fetched in the background as soon as a repository is opened, so these folders open at once (`Prefetch=1`).
- The debug log `GitRepos.log` moves to `GitRepos.log.old` at 2 MB.

### 4.4.2 (2026-12-11)
- Right click on the plugin folder, **Properties**, opens the settings window (as it already did on the `[..]` row).

### 4.4.1 (2026-12-11)
- **Clear results**: a row in the folder *Search results* (and **Del** on that folder) drops the search result and returns to the root; nothing in the repositories changes.
- **No push to somebody else's repository**: a branch that follows a remote of another owner (a fork's `upstream`, for example) counts as "no remote branch": no `↑7 upstream∕main` row, it is not in *To push* or *Push all*, and Push in the commit window goes to your `origin` (`push -u origin HEAD`).

### 4.4 (2026-12-11)
- **`Groups=0`**: no group folders in the root, all repositories in one flat list (like Ctrl+B); the groups stay in `GitRepos.groups.txt` and come back with `Groups=1` (the default). **`Filters=0`** hides the four category folders (Need attention, With changes, To push, To pull). Both are check boxes in the settings window, tab Panel.
- **Del on a "not cloned" row** (a repository only on GitHub) now says that there is no local copy and shows a **clickable link** to the repository's Settings on GitHub (Danger Zone); after OK the GitHub list is asked again. The plugin itself never deletes anything on GitHub.

### 4.3 (2026-12-11)
- **Del on a local repository** moves its folder to the Recycle Bin after a question that says what would be lost (changes not committed, commits on no remote, stashes, ignored files); when there is something to lose you type the folder name to confirm. The repository leaves the list, its entry in `Roots=` and its group. `DeleteLocal=0` turns it off. The repository on GitHub is never touched.

### 4.2 (2026-12-11)
- **New repository** (a row of the root): publish a folder, or a folder that does not exist yet, as a repository: a window with the folder (Browse..., or **Other panel** = the folder of the other Total Commander panel), the name, visibility, description and group; then `git init`, the first commit, the repository on GitHub through the API (no `gh` needed), `git remote add origin` and `git push -u origin`. Before it you see how many files go into the commit, with a warning for big files and for what looks like secrets. A folder with an origin is left alone; nothing is deleted. Also from a button of Total Commander (`rundll32`, see the README). New setting `NewRepoSsh`.
- The Open issues folder lists only your own repositories (not the ones opened by link), asks GitHub for all of them at once (about three times faster), and all GitHub calls share one connection (the proxy is detected once).

### 4.1 (2026-12-11)
- **Open issues**: a folder of the root that gathers the repositories with open issues, so a new issue is not missed. The *Status* column says how many (`● 2 issues`, `● 1 issue  + 2 PR`); pull requests of bots are not counted as issues. Works for repositories on this PC and the ones only on GitHub; only the repositories that the GitHub list says have something open are asked, and Ctrl+R in the folder asks again. It has an icon of its own.

### 4.0 (2026-12-11)
- **Push all** (a row of the root and of every filter folder): `git push` for every repository with commits the server does not have yet. A list with the number of commits and a question first, a progress window with Cancel, one summary with what was pushed and what failed and why. Only a plain push of a branch with an upstream, no `--force`, no merge; the Archive is skipped; a refused repository stays as it was.
- **Search repositories** (a row of the root): a phrase is looked for in all repositories at once in their names, commit messages (all branches), file names and file contents (`git grep`, `SearchContents=0` turns the contents off). The result is the folder **Search results** in the root with the very same repositories; the *Status* column says where it was found (*found: commit, contents*). A progress window with Cancel; the Archive is searched too.
- **Stashes** inside a repository (only when it has any): F3 shows what a stash holds, Enter restores it (`git stash apply`, asked first, the entry stays), Del drops the entry. An entry is found by its hash, so a shifted position can never drop another one.
- **Pull requests** and **Issues** inside a repository (local with a GitHub origin and GitHub-only ones): the open ones, F3 = title, author, labels, dates and the text, Enter = the page in the browser; columns *Status* (labels), *Subject*, *Author*, *Remote*. One request for both, cached; a repository with Issues switched off, no access or no network shows one row that says so, not an error. `Issues=0` hides both folders.
- **IdleDays** column: days since the last commit, a number that sorts, for repositories on the PC and GitHub-only ones; find what you no longer touch and move it to the Archive group.
- **A clone stays in its group**: a repository that was in a group while it only lived on GitHub is put into the same group after *Clone*.
- **Update repository** says what it did (N commits pulled / already up to date / not pulled and why) instead of staying silent; **Update all** and **Push all** refresh the panel when they finish.
- **No dots in the names of the action rows** (*Update all*, *Clone*, *Open by link*, *Commit and Push*): the trailing `...` crowded the Type column.
- Five new icons (Push all, Search, Stashes, Pull requests, Issues); two new settings in the window (*SearchContents*, *Issues*).

### 3.3 (2026-12-10)
- **Groups: your own folders in the root.** A long list can be sorted into groups (for example *Textbooks*, *Plugins*, *Archive*). Create one with **F7** in the root, move repositories into it with **F6 / F5 or by dragging** them onto the group folder (or from a group back to the root), rename a group with **F6 / Shift+F6**, and dissolve it with **Del**: its repositories simply return to the root, nothing is deleted, neither on disk nor on GitHub (Total Commander asks "delete the folder?" once, that is its own question). In an empty group, **Enter** on the row *Group is empty* removes the group too.
  - A group holds local repositories and those that are only on GitHub; one level, one group per repository (groups do not nest). The group row shows how many repositories it holds in the *Status* column and has an icon of its own. The repositories inside work exactly as before (branches, releases, commits, Commit and Push, columns, icons).
  - The root lists the groups and the repositories that are in no group. **Local** and the four filter folders still list everything flat.
  - The groups are kept in `GitRepos.groups.txt` next to the plugin: `[Group]` and below it one repository per line, UTF-8; it can be edited by hand and is re-read when it changes.
  - A name that cannot be a group (empty, with `\ / : * ? " < > | [ ]`, or the name of a repository or a service row, which the group would hide) is refused with a message that says why.
  - The group **Archive** (**Архів**, **Архив**) is meant for repositories you no longer touch: they are not asked for their state in the background, not fetched by `AutoFetch=`, skipped by *Update all* and left out of the filter folders. Open one and everything works as before.
  - F5 / F6 on a whole repository only puts it into the group: nothing is copied or walked through (before, Total Commander would have walked the repository folder by folder, for a GitHub-only one through the API), and a refusal is shown once, not once per subfolder.
- **"Update repository" says what it did**: it used to be silent when all went well. Now a short box tells the result: *Updated: N commit(s) pulled*, *Already up to date*, or *N new commit(s) on the server, not pulled automatically* with the reason (unpushed commits or uncommitted changes), or that the branch has no upstream. An error is shown as before.
- **No dots in the names of the action rows**: *Update all*, *Clone*, *Open by link* and *Commit and Push* lose the trailing `...`, which crowded the Type column.
- **The hint is where you look for it**: the keys are in the README (*Groups* and *Keys*) and on the first tab of the settings window.
- **Smooth dialog icons**: the round `?` / `!` / `i` badge of the plugin's own dialogs is drawn with GDI+ (anti-aliased) instead of a jagged GDI circle (the old drawing remains the fallback).
- **Debug log** (`Debug=1`): it now also records the quick calls (status info, delete, remove folder, move, make folder), and it no longer changes the error code that Total Commander reads after a call; with the log switched on Del on a group used to be silently ignored because of that.
- The ANSI variants of the calls (`FsStatusInfo`, `FsDeleteFile`, `FsRemoveDir`) are exported as well, next to the Unicode ones.

### 3.2 (2026-12-06)
- **Amend / undo** in the Commit and Push window: add forgotten files to the last commit and/or change its message (`git commit --amend`), or, with nothing to add, **undo the last commit** (`git reset --soft`: the files return to the list of changes, the message to the field). Only while the commit is not pushed, asked first; the old commit stays in `git reflog`.

### 3.1 (2026-12-06)
- **Open by link:** a repository of any owner by its GitHub URL, shown among your repositories, browsable without cloning.
- F3 on "Already active" says that the files in a branch folder are its last commit, not the working folder.

### 3.0 (2026-12-06)
- **Make the branch active** inside a branch folder: `git switch` with a confirmation, automatic `git stash` of the working changes under the branch you leave and an offer to restore them when you return; remote branches get a tracking local branch.
- **The active branch is always visible:** the row `-> Working folder` shows it in the Branch column, and a repository without an upstream gets the summary row `bugfix  (no upstream)` (F3 explains how to link it) instead of no row at all.
- **Branch column for commits:** the current branch plus other branches and tags at the commit. Commit names are date, time and short hash.

### 2.3.1 (2026-12-06)
- **F3 on a row shows what Enter will do** instead of "Error loading file": *Update repository*, *Update all...*, *Settings*, *Clone...*, *Commit and Push...* (the text, then `git status`) and the placeholder rows *No tags* / *No releases*.
- **F3 on *Clone...* no longer starts a clone** into Total Commander's temp folder (F5 still clones into the other panel).

### 2.3 (2026-12-06)
- **Browse the repository at any commit:** Enter on a commit in **Commits** opens the files as they were at that commit (also for repositories that exist only on GitHub); F3 still shows the patch. Read-only, no checkout. The commit name is date, time and short hash.

### 2.2.1 (2026-12-06)
- **[..]** has one icon (a green arrow up) in all folders of the plugin; it used to differ from repository to repository.
- **Empty folders:** a repository without releases or tags shows one row (`No releases` / `No tags`) instead of an error beep.
- **Dialogs in the style of Total Commander:** the questions and messages of the plugin (Update all, clone, commit window, errors) are one own window in the colours of the TC theme (dark or light) instead of the grey system message box. **Update all...** has the same arrows icon as **Update repository**.
- **Update repository** also asks GitHub again: a new release, a changed README or the site settings show up without pressing Ctrl+R in the Releases folder.

### 2.2 (2026-12-06)
- **Update repository:** a row inside a repository, the same as Ctrl+R there plus the server is asked: in the background `git fetch --prune`, and `git pull --ff-only` only where it is safe (clean working folder, nothing to push, new commits on the server); then the panel is reread. Silent on success, a message on an error.

### 2.1 (2026-12-05)
- **Website:** a repository with GitHub Pages gets the row `Website` (Enter opens the site, F3 shows the address, the branch and folder it is built from, and the build status); the repositories without Pages do not get it.
- **README:** the file named README (README.md, then .markdown, .txt) is shown, not `README-html.md` or `README_UA.md` that happened to sort first.

### 2.0 (2026-12-05)
- **No double icons:** the special rows (Need attention, With changes, Update all, Overview) lost the symbol in front of the name; the icon alone marks them. Arrows stay where they say something: → (jump), ↑ / ↓ (push / pull). Commit and Push... has a pencil icon and the summary row an up-down arrows icon, both instead of a folder. Settings has a gear icon. The section folders (Branches, Tags, Releases, Commits, Changes, Working folder, GitHub) are tinted in their own colour with a large white glyph, so that they differ at 16 px; the git diamond on a repository is bigger.

### 1.9 (2026-12-05)
- **Settings window:** the root row **⚙ Settings** (Enter) opens a window with tabs (Repositories, Panel, GitHub, Viewer): check boxes, fields and lists for the keys of `GitRepos.ini`, so nothing has to be remembered; dark and light themes, **Open ini** for the rest. Only changed values are written, comments stay; an emptied field returns the default. After OK the panel is refreshed. `SettingsEntry=0` hides the row.
- **Removed:** the import of `gitview.json` (`ImportGitview`) - the old plugin is gone.

### 1.8.1 (2026-12-05)
- **`→ Working folder` can open in the other panel:** `WorkFolderOtherPanel=1` in `GitRepos.ini` (default 0 = this panel, as before).
- **Download counts** are documented: the *Downloads* column (sum per release, per file inside a release); add `[=<fs>.Downloads]` to the column set.

### 1.8 (2026-12-04)
- **The root opens at once:** the list of GitHub repositories is kept in a file next to the plugin (`GitRepos.github.cache`) and renewed in the background (before, the first opening of every Total Commander session waited ~2 s for GitHub).
- **F4 on the README** of a local repository edits it in place (Total Commander puts the saved file back); before, saving ended with a transfer error. Every other file inside a repository stays read-only.
- **Commit window:** buttons show **Push ↑N** / **Pull ↓N**; after the last commit the right pane lists what is not pushed / not pulled, and Push is highlighted.
- **Entering the plugin is fast:** the states of the repositories (branch, changes, ahead / behind) are kept in `GitRepos.state.cache` next to the plugin and shown at once after Total Commander starts; they are renewed in the background (at a low priority, never while you open a folder). Icons and columns never wait for `git` any more, and a running AutoFetch does not make the panel stall.
- **F3 on `→ Working folder` and `→ Repository on GitHub`** shows the target (a path / a link) instead of an error; Enter works as before.

### 1.7 (2026-12-03)
- **Summary row** `↑2 ↓23  origin∕dev` as the first item of a repository; F3 lists the commits on each side.
- **AutoFetch=** (minutes): quiet background fetch so that the arrows are up to date.

### 1.6 (2026-12-03)
- **One root list:** repositories only on GitHub are listed together with the local ones (Status: ☁ not cloned); the folders *Local* and *☁ GitHub* are gone from the root (old paths still work).
- Repositories cloned by F5 outside `Roots=` are remembered in the ini (`[Clones]`).
- **F5 on ↓ Clone...** clones into the folder of the other panel.

### 1.5 (2026-12-03)
- **☁ GitHub: Branches, Tags, files and Commits** of a repository that is not cloned, through the GitHub API (read files, copy them out, view a commit as a patch).
- **Markdown viewer: links are clickable.**
- **Update all** shows a progress window with Cancel.
- `GitHubAffiliation=` adds repositories of your organisations and collaborations to **☁ GitHub**.

### 1.4 (2026-12-03)
- **Filters in Local:** ⚑ Need attention, ✎ With changes, ↑ To push, ↓ To pull.
- **⟳ Update all...**: `git fetch --prune` and, where safe, `git pull --ff-only` for the repositories of a Local folder; one summary at the end.
- **☁ GitHub without a login** shows a file that explains why and what to do (`gh auth login`, `GitHubUser=`, `Token=`).

### 1.3 (2026-12-03)
- **☁ GitHub** in the root: your repositories on GitHub with README, releases, the page and **↓ Clone...** (`git clone` into the first folder of `Roots=`, then goes there).
- **README.md** as the first item of every repository (F3 / Enter).
- **Markdown viewer** in the Lister part (headings, lists, tasks, quotes, code, tables, links); by default only for files that Total Commander copies to its temp folder, `Markdown=2` for all `.md`.

### 1.2.1 (2026-12-02)
- **Entering the plugin is fast again.** The icons and columns of the root no longer wait for about a hundred `git` runs (the panel used to stand for ~2 seconds). They use the state read within the last 5 minutes while git has not changed (index, HEAD, refs); the background round refreshes it. Entering the plugin again is no longer taken for Ctrl+R (that dropped every state and scanned the disk again); **Ctrl+R** still re-reads everything.
- The `..` row no longer makes the plugin look for repositories again and again.
- `Debug=1` in `GitRepos.ini` writes `GitRepos.log` next to the plugin (every call of Total Commander with its duration), for bug reports.

### 1.2 (2026-12-02)
- **→ Repository on GitHub** in every repository whose `origin` is on GitHub: Enter opens its page in the browser (next to → Working folder; Alt+Enter on any item already opened its own page).

### 1.1 (2026-11-27)
- **Patch viewer** (Lister plugin, `GitRepos-Lister-1.7.zip`): commit cards, a clickable file table with bars, file banners, old / new line numbers, tinted lines, changed words marked; `]` `[` `L` `W`.
- **ⓘ Overview** in the root and in every repository.
- The version is in the DLL (`version=` in `pluginst.inf`).

### 1.0 (2026-11-26)
First public version.

## License

Freeware: free for private and commercial use; you may share the unchanged zip. The source code is not published. See [LICENSE](LICENSE).

Bugs and ideas: [issues](https://github.com/sergiokapone/tc-gitrepos/issues).

## Support

GitRepos is free and has no ads or paid version. If it saves you time, you can support its development:

- **[monobank jar](https://send.monobank.ua/jar/7EiyaxfeWZ)** (cards of any bank, Apple Pay / Google Pay),
- or the **Sponsor** button at the top of this repository.

A star on GitHub and a word on the Total Commander forum help too. Thank you!

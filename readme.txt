GitRepos 4.8.0 - git repositories in Total Commander (file system + Lister plugin, 32 and 64 bit)
==============================================================================================

GitRepos shows all your git repositories as one virtual folder in Network Neighborhood
("Git repositories"): their state at a glance, branches, tags, GitHub releases, commits
and uncommitted changes, an overview of each repository, plus a window to commit, pull
and push. The same DLL is also a Lister plugin that shows .patch / .diff files in colour.

INSTALLATION
  Open GitRepos-4.8.0.zip in Total Commander and confirm. Then: Network Neighborhood
  (\\\ in the command line) -> "Git repositories".
  Recommended: also open GitRepos-Lister-4.8.0.zip and confirm (the patch viewer). If another
  viewer takes .patch files first, move GitRepos up in Configuration > Options > Plugins >
  Lister plugins > Configure.
  Needs Git for Windows (git.exe in PATH, or Git= in the ini). Optional: the GitHub CLI
  logged in ("gh auth login") for private releases and more GitHub requests per hour.
  Nothing else to install: the plugin uses only DLLs that every Windows has. GitHub parts (your
  repositories, issues, pull requests, releases, README) go to api.github.com over HTTPS and need
  internet and, for private repositories, a login (gh auth login, Token= or GitHubUser=). Clone
  and push over SSH use the SSH key of your Git. The plugin writes GitRepos.ini, GitRepos.groups.txt
  and two cache files (GitRepos.github.cache, GitRepos.state.cache) next to itself.

THE ROOT
  - The plugin root is one list: repositories on this PC, and those only on GitHub (Status "not cloned"), then the folders "Need attention" (not shown when empty), "Open issues" and "Pull requests", Overview and Pull all.
  - Every git repository under <drive of Total Commander>\Projects (5 levels deep) is a folder.
    Other places: Roots= (folders and single repositories, one list in the settings window) in GitRepos.ini.
  - Icons: clean / uncommitted changes / commits not pushed.
  - Columns: Branch, Status ("clean", "2 modified 1 new", up/down arrows = to push/pull),
    Commit, Subject (last commit), Author, Remote (origin URL), Path, Downloads,
    IdleDays (days since the last commit, a number: sort by it to find what you no longer touch).
  - States are read in the background, several repositories at once.

GROUPS (in the root)
  - F7 in the root: a new group (a folder of your own). F6 (or drag) on a repository: move it into a group
    or back to the root. F6 / Shift+F6 on a group: rename. Del on a group: dissolve it (the repositories
    return to the root; nothing is deleted on disk or on GitHub). One level, one group per repository.
  - Kept in GitRepos.groups.txt next to the plugin: [Group], then one repository per line.
  - The group "Archive" (Архів, Архив): its repositories are not read in the background, not fetched,
    skipped by "Pull all" and left out of the filter folders.

NEW REPOSITORY (a row of the root)
  - Enter opens a window: the folder (type it, "Browse..." or "Other panel" = the folder of the other
    Total Commander panel; a folder that does not exist is created), the name on GitHub, visibility,
    description, group, and "On GitHub and on this PC" / "Only on this PC".
  - You are told how many files go into the first commit, with a warning for files over 50 MB and for what
    looks like secrets (.env, keys). Then: git init, the first commit (an empty folder gets a README.md), the
    repository on GitHub through the API (gh is not needed; a login, Token= with the repo right), git remote
    add origin and git push -u origin. A folder that already has an origin is left alone; nothing is deleted.
  - A button of Total Commander (optional): Command rundll32.exe, Parameters
    "<TC folder>\PlugIns\WFX\GitRepos\GitRepos.wfx64",GitReposNewRepo "%T"   (see the README).

DELETE A LOCAL REPOSITORY (Del)
  - Del on a local repository moves its folder to the Recycle Bin after a window that says what would be lost:
    changes not committed, commits on no remote, stashes, ignored files. When there is something to lose you type
    the name of the folder to confirm. DeleteLocal=0 turns it off.
  - The repository on GitHub is never touched (delete it in its Settings, Danger Zone, on github.com); Del on its
    "not cloned" row only says so.

OPEN ISSUES AND PULL REQUESTS (two folders of the root)
  - RootBottom=1 (settings, tab Panel): these two and "Need attention" go below the repositories.
  - They list the open issues / pull requests of all your repositories, one row each:
    "repository #12 - title". Enter opens the page on GitHub, F3 shows the description; the number beside the
    folder is there without entering it. Ctrl+R asks GitHub again. Issues=0 / PullRequests=0 hide the folders.
    Needs the GitHub access of the repository list (gh auth login, Token= or GitHubUser=).

PUSH ALL AND SEARCH (rows of the root)
  - "Push all": git push for every repository with commits the server does not have yet (asked first, with the
    list; a progress window; one summary). Plain push of a branch with an upstream, no --force, no merge.
    In a filter folder only its repositories; the Archive is skipped. A refused repository stays as it was.
  - "Search repositories": a phrase is searched in all repositories: name, commit messages (all branches),
    file names and file contents (git grep; SearchContents=0 = not the contents). The result is the folder
    "Search results" in the root (the same repositories); the Status column says where it was found.

FILTERS AND UPDATE ALL (in "Local")
  - The folder "Need attention" (in the root) lists the repositories with changes or commits to push or pull; the
    Status column says what each one waits for. The folder shows their number and is not shown when there are none.
  - "Pull all" (in Local and in every filter folder): git fetch --prune for each repository of
    that folder and, only where safe (clean working folder, nothing to push, new commits on the
    server), git pull --ff-only. One summary at the end. Nothing is merged, deleted or overwritten.

GITHUB (repositories only on GitHub are in the root list)
  - Without a login the folder holds a file that says why and what to do (gh auth login, or
    GitHubUser= / Token= in GitRepos.ini); F3 shows it.
  - Your repositories on GitHub, also the ones that are not on this PC (needs "gh auth login",
    a Token= or GitHubUser= in GitRepos.ini). Columns: language, stars, private/public, cloned.
  - Inside (no clone needed): README.md, Branches and Tags (files, F3/F5), Releases, Commits
    (F3 = the patch), the page on GitHub, the working folder (when cloned) and
    "Clone": asks, runs git clone into the first folder of Roots= and goes there.
  - Ctrl+R asks GitHub again.

INSIDE A REPOSITORY
  README.md       the README of the repository; Enter/F3 shows it in colour (Lister part)
  Branches        local and remote branches; current one marked; ahead/behind; Enter = its files.
                  "Delete merged branches" (when there are some): git branch -d after a question
  Tags            all tags; Enter = the files of that tag (nothing is checked out)
  Releases        GitHub releases: assets (F5 downloads), "Release notes.md", "Source code.zip"
  Pull requests   open pull requests (GitHub origin); F3 = the text, Enter = the page in the browser
  Issues          open issues, the same way
  Actions         the last runs of GitHub Actions (Pages builds too); the folder row sums them up;
                  F3 = jobs and failed steps, Enter = the page in the browser
  Commits         the last 300 commits; Enter/F3 = the patch, F5 = save as .patch
  Stashes         git stash entries (only when there are any); F3 = what it holds, Enter = restore
                  (git stash apply, the entry stays), Del = drop the entry
  Changes         uncommitted files; F3 = the diff, Enter = the commit window
  Every folder can be hidden: settings window, tab Folders (ShowTags=0 ..., Issues, PullRequests, Actions).
  Settings row     Enter opens the settings window (check boxes, fields); the same keys are in GitRepos.ini
  -> Working folder        Enter goes to the real folder (WorkFolderOtherPanel=1 in the ini: in the other panel)
  -> Repository on GitHub  Enter opens the repository page on GitHub (origin on GitHub only)
  Commit and Push       Enter opens the commit window; F3 = git status
  (i) Overview             F3/Enter: state, history, activity per week, authors, file types,
                           most changed files, recent commits (the root has one for all
                           repositories: which need attention, all by last commit)

  Names show "/" as U+2215 and ":" as U+A789 (Windows does not allow them in file names).

COMMIT AND PUSH WINDOW (theme and language of Total Commander)
  - Changed files with check boxes: checked = in the next commit (git add / git restore --staged).
  - Draggable splitter between the file list and a coloured diff with line numbers and word highlights.
  - Commit message, Commit (Ctrl+Enter), Commit + Push, Amend / undo (forgotten files, new message or undo for the last unpushed commit).
  - Fetch, Pull (fast-forward only, never creates a merge), Push (sets the upstream of a new branch).
  - Cancel button (or Esc) stops a running git command and its child ssh process.
  - Right click on a file: open, show in folder, copy path, check/uncheck all, add to .gitignore.
  - Esc closes, F5 refreshes. Nothing is ever deleted or reverted.

MARKDOWN (Lister part): README.md with headings, lists, quotes, code, tables, links. By default
  only for files that TC copies to its temp folder (a README from the plugin); [View]
  Markdown=2 in GitRepos.ini takes every .md. After updating add EXT="MD" to the detect string
  (Lister plugins > Configure) or install the Lister zip again.

PATCH VIEWER (Lister plugin: .patch, .diff, .rej and the overviews)
  - A card per commit (subject, author, dates, hash, message) and a table of its files with
    +added -removed and a bar; click a row to jump to the file.
  - Every file with a banner (status, rename, mode); hunks with old/new line numbers; added
    and removed lines tinted, the changed words inside a line marked.
  - ] / [ next / previous file, L line numbers, W wrap, Ctrl+C, Ctrl+A, F7 search.

KEYS
  Alt+Enter   open the item on GitHub (repository, branch, file, commit, release);
              without GitHub: go to the working folder
  Ctrl+R      root: look for repositories again; a repository: re-read it; Releases: ask GitHub again
  F3 / F5     view / copy out files of branches, tags and releases
  F7 / F6 / Del   root: new group / move a repository into a group, rename a group / dissolve a group

SETTINGS  (copy GitRepos.ini.example to GitRepos.ini next to the plugin; all keys optional)
  Roots, Depth,
  Git, Token, UseGhToken, Commits, Releases, SourceZip, DefaultColumns, Threads, Overview, Groups, Filters, Theme,
  Language; [View] LineNumbers, Wrap, FontSize for the patch viewer (its ini is the one next to
  GitRepos.wlx64).
  Every key is explained in GitRepos.ini.example.

LOCALIZATION (lang\*.lng)
  External UTF-8 translation files live in lang\ next to the plugin (en.lng, uk.lng, ru.lng included;
  built-in English fallback). Copy lang\en.lng to lang\<code>.lng to add your own language — it appears
  automatically in the Settings Language list.

SAFETY AND PRIVACY
  - Browsing never writes to a repository (git status runs with --no-optional-locks).
  - Network: api.github.com (release lists), github.com / codeload.github.com (downloads you
    ask for), and whatever git fetch/pull/push contacts. No telemetry, no update checks.
  - The GitHub token (from Token= or "gh auth token") is kept in memory only and is sent
    only to api.github.com.

LIMITS
  Releases: GitHub only. A repository nested inside another one is not found by the scan
  (add it to Roots=). Commits shows the current branch. Git LFS files appear as pointers.

Full description with screenshots: https://github.com/sergiokapone/tc-gitrepos
Freeware, see LICENSE.txt.

SUPPORT
  GitRepos is free. If it saves you time, you can support the work:
  https://send.monobank.ua/jar/7EiyaxfeWZ  (or the Sponsor button on the GitHub page). Thank you!

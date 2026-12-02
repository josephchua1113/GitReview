# git_history.py: decisions the spec didn't cover

1. **Parsing.** `git log` runs with `-z` and NUL-separated fields. A NUL byte can't appear in a commit message, name, email or date, and `-z` stops git from quoting unusual paths (tabs, newlines, non-ASCII characters). The command also adds `--encoding=UTF-8 --no-color --no-show-signature --no-mailmap`, so user git config can't change the output. Output that doesn't parse becomes an error for that repository. Nothing is dropped silently.
2. **Remote-only refs.** Branches are listed with `%(refname)` instead of `%(refname:short)`. The short form turns into `remotes/origin/...` when a local branch has the same name, and that would silently hide the remote branch. `git log` also uses full `refs/remotes/...` names, so a local branch or tag with the same name is never read.
3. **Versions** are compared part by part as numbers. When the shared parts are equal, the version with more parts is higher, so `19.17` < `19.17.0` < `19.17.1`. With `hotfix/SG_19.17` and `release/SG_19.17.0` both present, the base is `release/SG_19.17.0`. When `release/` and `hotfix/` branches share the closest lower version (for example `release/SG_19.17.0` and `hotfix/SG_19.17.0`), the one `release/` branch is the base. The page lists the hotfix branch under "Same version as base" and tags it "not used". Any other same-version tie, such as two `hotfix/` branches like `19.17.0` and `19.017.0`, or two `release/` branches, is still an error. Leading zeros don't count (`19.017.0` = `19.17.0`). As a consequence, for target `19.18.0` a branch `19.18` counts as lower and can become the base. Country is ASCII letters only and is case-sensitive. Version is ASCII digits and dots.
4. **Error vs. No change.** Fetch failure, no lower branch, a tie and parse or git failures go in the red **Errors** group at the top. A missing target branch and an empty `base..target` go in the **No change** group. Within each group, repositories are sorted alphabetically, ignoring case. Files are sorted the same way.
5. **Renames and copies** are listed under the new path. The entry shows `old → new` and the score, for example `R087`. Searching the old path also finds the entry.
6. **Author email** (`%ae`) is shown next to the name and is searchable. It is left out when it is empty.
7. **Commit messages.** Only the trailing newline that git adds is removed. Everything else is shown unchanged.
8. **DIFF_URL_TEMPLATE** is `{"commit": ..., "compare": ...}` (a 2-tuple also works). It is checked at startup: only known placeholders are allowed, and it must start with `{base_url}` or `http(s)://`. `{path_sha1}` was added for self-hosted GitLab anchors. The template is used only for hosts that aren't recognised. Branch names are encoded with `/` as `%2F`. Paths keep `/`.
9. **Remote URLs.** Credentials in https URLs are removed, and ssh ports are dropped. Azure's `git@ssh.dev.azure.com:v3/org/proj/repo` becomes `https://dev.azure.com/org/proj/_git/repo`. Older `*.visualstudio.com` Azure URLs aren't recognised and need the template. Local paths and `file://` remotes give no links.
10. **Links not narrowed to the file.** Azure DevOps commit and compare links open the whole commit or compare page, because no file parameter or anchor could be confirmed. Bitbucket's `source%0Ddestination` order and its `#chg-<path>` anchor come from Bitbucket's UI behaviour, not from written documentation. Check one generated Bitbucket link before relying on it.
11. **Filters and print.** Search and the status filter hide only individual entries. Error and No change repositories are never hidden. A banner says when a filter is active, and a repository whose entries are all filtered out shows a "no entries match" line. Printing expands every section and ignores filters, so the printout is always complete. Merge commits without files have their own status checkbox, "Commits with no file changes".
12. **Inputs and environment.** `REMOTE_NAME` may not contain `/`, because the `<remote>/` prefix must be unambiguous. git runs with `GIT_TERMINAL_PROMPT=0`, so a fetch never waits for a password, and inherited `GIT_DIR` and `GIT_WORK_TREE` are removed. There is no fetch timeout.
13. **Layout.** Each repository shows a two-column table. Column 1 is the file path, with its Compare link and anchor, and stays visible while you scroll that file's commits. Column 2 holds the changes: status badge, message, date, commit id and user. Column 2 can be collapsed for one file (its "Changes" toggle) or for every file at once ("Hide changes column" in the toolbar), which leaves a compact list of files. Everything is open by default. On narrow screens the columns stack. Printing always includes both columns.
14. **BITBUCKET_BASE_URL** is a new setting in the configuration block, for example `"https://bitbucket.mycompany.com"`. When it is set, every repository's links are built from it. The project (or workspace) and repository name come from each repo's remote URL: the last two parts of its path, after `scm/` if there is one. A path with `~user` gives a personal-repository link. `https://bitbucket.org` uses Bitbucket Cloud link formats. Any other address uses Bitbucket Server / Data Center formats under `<base>/projects/<KEY>/repos/<repo>`:
    - commit diff: `/commits/<sha>#<path>`
    - compare diff: `/compare/diff?sourceBranch=refs/heads/<target>&targetBranch=refs/heads/<base>#<path>`. The source is the target release and the target is the base.
    - file: `/browse/<path>?at=<target commit>`

    Only the file format is confirmed by Atlassian's API docs. The commit and compare formats are the ones Bitbucket Server's own pages use, but Atlassian doesn't document them, so click one of each on your server. Setting BITBUCKET_BASE_URL together with DIFF_URL_TEMPLATE is a configuration error.
15. **File links.** Each file in column 1 now has a **File ↗** link, on every platform. It opens the file as it is at the target branch's current commit, read with `git rev-parse`. It appears only when the file exists in that commit (checked with `git ls-tree`), so deleted files have no file link. DIFF_URL_TEMPLATE accepts an optional `"file"` template with a new `{target_commit}` placeholder.
16. **FALLBACK_BASE_BRANCH** is a new setting, `"master"` by default. If the target branch exists but no `release/` or `hotfix/` branch of the same country has a lower version, the base becomes `<REMOTE_NAME>/master`. This is a change you asked for: the original spec allowed no fallback. Repositories that use the fallback get a "fallback base" tag in the overview and in the repository header, plus a "Fallback base" line explaining why. If `origin/master` doesn't exist either, the repository shows "No previous branch found…" and the message says the fallback branch was not found. The fallback is never used when the target is missing or when there is a tie. Set it to `None` to turn the fallback off, or to another name such as `"main"`.
17. **Code diff column.** A new collapsible column sits between the file name and the commits column. It shows that file's part of `git diff <base>...<target>`: what the target changed since it branched from the base, the same scope as the commit list. One `git diff` runs per repository rather than one per file. `--name-status -z` names the files exactly, and the patch is split at each `diff --git` line. Generating a 244-file release went from 5.7 s to 0.3 s. Renames are detected across the whole range, and both the old and new path rows show the rename. Only the code changes are shown. git's per-file header (`diff --git`, `index`, `---`, `+++`, mode lines) is left out. Every line from the first `@@` hunk header on is kept unchanged and colored by type: added, removed or hunk header. A file with no hunks, such as a pure rename or a binary file, keeps its descriptive header lines (for example `rename from a.txt` or `Binary files … differ`), because otherwise its cell would be empty. Long diffs scroll inside a box with a 600 px maximum height, and printing shows them in full. You can collapse the column for one file, or for every file with "Hide code diff column". If the diff fails, the code diff cells show the error and the commit list is still shown. File names that aren't valid UTF-8 now get their diff too. Search doesn't look inside diff text.
18. **Statistics page** (`STATS_OUTPUT_FILE = "stats.html"`; set it to `None` to skip it). This is a separate page, written next to the review page, and the two pages link to each other. The original "no counts or categories" rule still covers the review page; this page exists because you asked for counts and categories. For each repository with changes, it lists every file in the same `base..target` scope with:
    - **Commits:** how many commits changed the file. This matches the number listed under the file on the review page.
    - **Users:** how many different author names made those commits. Hovering shows the names.
    - **Commit messages:** a collapsible list (closed by default) with each commit's full message, status, date, id and author.

    The file name links to that file on the review page. Merge commits that change no file aren't counted. Error and No change repositories are listed at the top with their reason.

    **Type groups** come from the file name only, never its folder or content. They appear in your order: Controller, Processor, Route, Config, API, Builder, Mapper, VO, Request, Response, Test, then Other. The name without its extension is split into words at `.`, `_`, `-` and camelCase, keeping acronyms such as `VO` and `API` together.
    - **Test:** the name starts with `test` or ends with `Test`, `Tests`, `Spec` or `IT`. For example `UserControllerTest.java`, `test_api.py`, `user.spec.ts` and `UserServiceIT.java`.
    - **Every other type:** the last word that names a type decides. `OrderRequestMapper.java` is a Mapper. Plurals and close forms count too: `routes`/`router` are Route, `configuration` is Config.
    - **Other:** files with no such word, for example `README.md` or `pom.xml`.
19. **More stats groups and the multi-user summary.**
    - **New name-based groups:** Properties (`.properties` files, or `properties`/`props` in the name), Util (`util`, `utils`, `utility`) and Constant (`constant`, `constants`, `const`).
    - **Folder groups apply only when the name matches no type.** A file inside a `resources/`, `routes/` or `template(s)/` folder at any depth goes to Resources, Route or Template. The innermost such folder decides. The file's name still takes priority: `resources/UserMapper.xml` stays a Mapper and `resources/application.properties` is Properties. Files in a `routes/` folder join the existing Route group rather than a separate one.
    - **Group order:** your original list, then Properties, Util, Constant, Resources, Template, then Other.
    - **Summary at the top:** for each repository, a table of the files changed by more than one user, with the file's type, user count, commit count and user names. It's sorted by user count, most first. Each file links to its row further down the page. A repository with no such file says so.
20. **Summary: tests left out, columns sortable.**
    - Test-type files are left out of the top summary. They still appear in the Test group lower on the page. A line under the summary heading says so.
    - Every summary column header (File, Type, Users, Commits, User names) can be clicked to sort. Click again to reverse the order. Number columns sort highest first on the first click, and text columns sort A to Z. Ties keep the default order. The default order is still most users first, and the Users header shows that.
    - The sorting is plain JavaScript on the page, with no extra files or libraries.
21. **Stats page tabs, and no-change repositories hidden.**
    - **Two tabs.** The page opens on the **Summary** tab, which holds only the sortable table of files changed by more than one user. The **Details** tab holds the per-repository, per-type tables with commit messages, plus the expand/collapse buttons.
    - **Links open the right tab.** A file or repository link in the summary switches to Details and scrolls to that row. Opening the page with such an address (for example `stats.html#stats/<repo>`) does the same.
    - **Printing** prints both tabs.
    - **Hidden repositories.** Repositories with no change no longer appear on the stats page. Repositories with an error (fetch failed, no base branch found) are still listed at the top under "Repositories with errors", because they hide missing data rather than an empty release. The review page (index.html) is unchanged and still lists every repository.
22. **Summary tab lists only repositories that have multi-user files.** A repository where no file was changed by more than one user no longer appears on the Summary tab. If no repository has such a file, the tab shows one line saying so instead of being blank. Those repositories still appear on the Details tab.
23. **Review page loading for large releases (one HTML file kept).**
    - **Compressed diffs.** Each file's code diff is stored in the page gzip-compressed and base64-encoded, then unpacked by the browser's built-in DecompressionStream (Chrome/Edge 80+, Firefox 113+, Safari 16.4+). This works when the page is opened from disk with a double-click. Nothing is cut or summarised: a test unpacks every diff and compares it with git's output, and the browser check compares every drawn line with the stored data.
    - **Drawn near the screen.** A diff is drawn when its row comes within about 1,500 px of the screen. Its height is reserved in advance, so the page doesn't jump. Rows far off screen also skip browser layout (CSS `content-visibility:auto`) until they come near. Each row carries an estimated height, so the scrollbar and jumps to a file stay accurate.
    - **"Search code diffs" box.** It searches every diff, unpacking them as needed. It shows the match count. Enter / ↓ goes to the next match and Shift+Enter / ↑ to the previous one. Each jump opens and draws that file, highlights the line and scrolls to it. If the match is in a file hidden by the path/status filter, it says so. The existing path/message/user search is unchanged.
    - **"Draw all diffs" button.** It draws everything, in batches, with a progress count. Use it before printing or before the browser's own Ctrl+F. Printing also starts it. A diff not yet drawn prints a note telling you to click Draw all and print again.
    - **Measured on a synthetic release** (1 repository, 1,495 files, 300 commits, 585,628 diff lines, Chromium on this machine):
      - **File size:** 19.3 MB, down from 67.8 MB in the old format.
      - **Open time:** 0.6–0.7 s, down from 21–23 s.
      - **Searching all diffs:** 1.4 s the first time, then about 0.1 s per jump.
      - **Draw all:** 2.9 s.
    - The browser-check scripts are in `browser-checks/`.
24. **Repositories in sub folders.**
    - **How the search works.** REPOS_FOLDER is now searched through sub folders. A folder with `.git` inside is a repository, and the script doesn't look further inside it. Any other folder is searched down to `REPO_SEARCH_DEPTH` levels below REPOS_FOLDER. This is a new setting in the configuration block. The default of 3 covers `REPOS_FOLDER/<group>/<repo>` with one level to spare. Set it to 1 for the old behaviour (direct sub folders only).
    - **Names.** A repository's name is its path below REPOS_FOLDER, for example `payments/api-service`. Two repositories with the same folder name in different groups therefore stay separate, including in links and anchors.
    - **Skipped folders.** The log lists only the highest folders where no repository was found, for example `teamB` and not every empty folder under it, and also empty folders next to repositories (`teamA/docs`).
    - **Symlinks.** A symlink pointing at a repository still counts as a repository. Symlinked folders are not searched further, so a link loop or a second link can't list the same repository twice.
25. **Bitbucket links on both pages.**
    - **Self-hosted Bitbucket is now detected from the remote URL, even with `BITBUCKET_BASE_URL = None`.** Before, a remote on your own Bitbucket host got no Compare, File or commit links unless BITBUCKET_BASE_URL was set, because the host isn't a known public site. Two kinds of remote are now recognised:
      - an `https://host[/context]/scm/<project>/<repo>.git` remote;
      - an `ssh://git@host:7999/<project>/<repo>.git` remote.

      The links are then built from that host. BITBUCKET_BASE_URL still wins when set, for example when the web address differs from the clone host.
    - **Stats page Details tab: each file name opens the file on Bitbucket.** It opens the file at the target commit, or the Compare diff when the file was deleted. Each file also gets `Compare ↗` and `File ↗` links, plus a small `Review page` link to the local review page.
    - **Stats page Summary tab:** the file name still jumps to its Details row, and the Compare and File links are added under it.
    - **Local remotes:** a Windows path used as a remote (`C:\...`) is now treated as local and gets no links, instead of a wrong link.
    - **Sample pages:** the click repository's remote is set to a made-up Bitbucket host (`bitbucket.corp.example`) to show the link layout. The fixture repositories have local remotes, so they show no links.
26. **File links go to Bitbucket only.** Clicking a file name opens it on Bitbucket in a new tab, on the review page and on both stats tabs. It opens the file at the target commit, or its Compare diff when the file was deleted. The "Review page" link per file is removed, and the Summary tab no longer jumps to the Details row. The only remaining links between the two local pages are the page-header links ("Per-file statistics page →" and "← Review page"). The `#` link-to-this-row anchor on the review page stays: it only scrolls within the same page. When a repository has no links (for example, a local-path remote), file names are plain text.
27. **Bitbucket mode: one temporary folder per repository.**
    - **When it's used.** Bitbucket mode is on when `PROJECT_REPOS` has entries. `REPOS_FOLDER` is then ignored. With `PROJECT_REPOS = []`, the script works exactly as before. The new settings are `BITBUCKET_URL`, `BITBUCKET_TOKEN`, `BASE_DIR`, `PROJECT_REPOS`, `PARALLEL_REPOS` (default 3), `FETCH_FILTER` (default `"blob:none"`) and `FETCH_TIMEOUT` (default 600 seconds).
    - **Repository names.** Entries are written `"PROJECT/repo"`, so repositories can come from several projects. That name is used on both pages, and the page header shows `BITBUCKET_URL` in place of `REPOS_FOLDER`. The clone URL is `<BITBUCKET_URL>/scm/<PROJECT>/<repo>.git`, or `https://bitbucket.org/<workspace>/<repo>.git` for Bitbucket Cloud, so the existing Bitbucket link detection builds the Compare and File links.
    - **Steps for each repository.**
      1. `git ls-remote --heads` lists the branches without downloading anything. The usual branch selection runs on this list. If the target is missing, there is no base, there is a tie, or the listing fails, the repository is reported and nothing is written to disk.
      2. `git init --bare` runs in a new folder under `BASE_DIR/_work`, followed by `git remote add origin <clean URL>`. Nothing is checked out.
      3. Only the target and base branches are fetched, with `--no-tags`. With `FETCH_FILTER = "blob:none"`, git downloads commits and folder listings up front, and file contents only for the files it needs for the log and the diff. On a test repository with 20 MB of old file history, the folder held 0.0 MB with the filter and 20.0 MB without it, and the pages were the same. If a server doesn't support filters, git does a normal fetch.
      4. The existing analysis runs unchanged and keeps everything in memory.
      5. The folder is deleted, also after an error or Ctrl+C.
    - **No shallow fetch.** `--depth` is not used. `base..target` and the code diff need the commit both branches started from, and a shallow fetch can cut it off.
    - **Parallel runs.** Branch listing runs 8 repositories at a time, because it uses no disk. Fetch, analysis and deletion run `PARALLEL_REPOS` at a time, so at most that many repositories are on disk at once. `PARALLEL_REPOS = 1` gives one repository at a time. Results are the same for any value. On Ctrl+C, repositories not yet started are skipped, the running git processes are stopped, and their folders are deleted.
    - **Token.** The token is typed into the configuration block, as requested. It reaches git only through environment variables of the git process (`GIT_CONFIG_COUNT`), as an `http.<BITBUCKET_URL>/.extraHeader`. That means it's sent only to the Bitbucket address, and it's never in the remote URL, `.git/config`, a command line or a log line. Bitbucket Server / Data Center uses `Authorization: Bearer <token>`, and Bitbucket Cloud uses Basic with the user `x-token-auth`. `credential.helper` and `GIT_ASKPASS` are emptied, so a wrong token gives a clear error and no credential manager window opens or saves anything. Error messages and log lines have the token replaced with `***`. `BITBUCKET_TOKEN` can also be a dictionary, `{"PAY": "...", "CORE": "..."}`, with one token per project. This mode needs git 2.31 or newer, which is checked at startup.
    - **Deletion on Windows.**
      - Each temporary repository has `gc.auto=0`, `maintenance.auto=false`, `core.fsmonitor=false` and `fetch.writeCommitGraph=false`, so no background git job keeps files open.
      - Read-only pack files are made writable before they're deleted.
      - A locked file (from antivirus or the search indexer) is retried 5 times over about 10 seconds.
      - A folder that still can't be deleted is logged and deleted at the start of the next run.
      - Only folders that contain the script's marker file (`git-review-temp-folder.txt`) are ever deleted, and the marker is deleted last. The script never deletes anything else in `BASE_DIR`.
    - **Timeout.** `FETCH_TIMEOUT` applies to every git command in Bitbucket mode, including a log or diff that downloads file contents. When it runs out, git and the helpers it started (git-remote-https, index-pack) are stopped together: on Windows with `taskkill /T`, elsewhere through a process group. This keeps a leftover helper from holding files open. The repository is then shown as an error.
    - **Code layout.** `process_repo` is now split into `apply_branch_selection` (choose branches), `analyse_repo` (read commits, files and diffs) and `record_repo_errors` (turn an exception into an error entry). Local mode and Bitbucket mode share these. Bitbucket mode has its own section in the file:
      - settings: `load_bitbucket_settings`, `parse_project_repo`;
      - token: `bitbucket_git_session`, `auth_header_value`;
      - git steps: `list_remote_heads`, `init_temp_repo`, `fetch_branches`;
      - folders: `create_work_folder`, `remove_work_folder`, `clean_work_root`, `temporary_work_folder`;
      - running: `process_bitbucket_repo`, `collect_bitbucket_reports`, `run_in_parallel`.
28. **Whole projects in PROJECT_REPOS.**
    - **Two kinds of entry.** An entry can be `"PROJECT"` (every repository in that project) or `"PROJECT/repo"` (one repository), and the two can be mixed, for example `["PAY", "CORE/web"]`. A personal project is written `"~user"`.
    - **Where the list comes from.**
      - On Bitbucket Server / Data Center, a project's repositories come from `GET <BITBUCKET_URL>/rest/api/1.0/projects/<KEY>/repos`, or `/users/<name>/repos` for `~user`. The script reads it 100 repositories per page and follows `nextPageStart` until `isLastPage`.
      - On Bitbucket Cloud it uses `https://api.bitbucket.org/2.0/repositories/<workspace>`.
      - The request carries the same token, as `Authorization: Bearer <token>`. With one token per project, it uses that project's token.
      - Redirects are never followed, so the token can't be sent to another address.
      - The list is sorted by repository name, and the project key is spelled the way the server returns it.
    - **Duplicates.** A repository named more than once, for example by both `"PAY"` and `"PAY/api"`, is processed once, where it first appears. Matching ignores case. The log says when this happens. Listing exactly the same entry twice is still a configuration error.
    - **Errors.**
      - If a project's list can't be read (unknown project, wrong token, server unreachable), the project appears as one red error entry named after it. The entry shows the HTTP status and Bitbucket's own message, for example "Project NOPE does not exist.", with the token masked. The other entries continue.
      - An empty project only adds a log line ("Project X: 0 repositories").
      - A broken page number or an unexpected repository name in the answer is also an error, so the script can't loop forever or build an unsafe clone URL.
    - **Code layout.**
      - entries: `parse_repo_entry` → `RepoEntry`;
      - REST API: `repo_list_url`, `http_get_json`, `list_project_repos`;
      - combining the entries: `resolve_repo_entries`, called by `collect_bitbucket_reports` before the branch listing.
    - **Tests.** The local Bitbucket stand-in now also serves the REST list in 2-repository pages, so paging is always exercised. 104 tests pass.
29. **Excel workbook (`EXCEL_OUTPUT_FILE = "review.xlsx"`; set it to `None` to skip it).**
    - **How it's written.** The file is written with the Python standard library (zipfile and XML), like the rest of the script, so nothing extra needs to be installed. It works in local mode and in Bitbucket mode.
    - **First tab, "Summary".** The columns are Project / Repo Name, Base Branch, Target Branch, File and Status.
      - There is one row for each changed file, so the File column can be filtered and sorted. The repository and branches repeat on every row.
      - Each file name is a link to that file's first row on its repository's tab. Status shows the file's commit count.
      - An Error or No change repository gets one row, with the reason in Status.
    - **One tab per repository with changes**, named `<Country>_<Version> - <repo>`, for example `SG_19.18.0 - PAY_api`.
      - The target branch is the same for every repository, so its country and version stand for "Branch". `/` isn't allowed in a tab name and becomes `_`.
      - Row 1 shows the full repository name and `base → target`.
      - The columns are: Filename, Number of commits, Number of users, Code diff, Type of modification, Commit message, Timestamp, User (`name <email>`) and Commit id.
      - Each commit that changed a file has its own row. The commit and user counts and the code diff sit on the file's first row, and the file name repeats on every row so filters work.
      - Type of modification is Added, Modified, Deleted, or `Renamed from old/path (87%)`.
      - Merge commits without file changes have a row "(commit with no file changes)".
      - Repositories with no changes get no tab, because there is nothing to list.
    - **Excel limits.**
      - **Tab names.** A tab name can have at most 31 characters and none of `[ ] : * ? / \`, and must be unique ignoring case. Characters that aren't allowed become `_`. A long name is shortened, and a ` ~2`, ` ~3` suffix keeps it unique.
      - **Cell size.** A cell holds at most 32,767 characters. A longer code diff is split at line ends into parts of about 32,000 characters. The parts go into the next rows of the same file, each starting with `[part n of m]`. Nothing is cut: joining the parts gives the whole diff.
      - **Control characters.** Characters XML can't store (control characters other than tab and line break) are written in Excel's `_xHHHH_` form, which Excel shows as the original character.
      - **Timestamps** stay as git's ISO text with the time zone, for example `2024-03-05T10:05:00+08:00`. They sort correctly as text.
    - **Layout.** On every tab the header row is bold and frozen, filters are turned on, long text wraps, and the code diff uses Consolas. Printing is landscape, fitted to the page width.
    - **Checked.** The tests read the workbook back with the standard library and compare every row with the report. They also check that every Summary link lands on the right row and that a 100,000-character diff splits and rejoins exactly. The sample (`sample-review.xlsx`, from the test repositories plus one generated 1,200-line file) opens in openpyxl and LibreOffice.
30. **"Overview" tab, first in the workbook.**
    - **Columns.** It has two columns:
      - **Repo - Branch Name**, for example `PAY/api - release/SG_19.18.0`. The branch is the target branch, without the `origin/` prefix.
      - **Number of files changed**: the same count as the rows for that repository on the Summary tab and its own tab.
    - **What's included.** Only repositories with at least one changed file appear. No change repositories, repositories with errors, and repositories whose only commits change no file are left out. The Summary tab still lists every repository with its reason.
    - **Order and links.** Rows are sorted by repository name, and each name links to that repository's tab.
    - **Tab order.** The workbook's tabs are now Overview, Summary, then one tab per repository.

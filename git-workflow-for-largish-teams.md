    There should be one -- and preferably only one -- obvious way to do it.
                                           The Zen of Python, by Tim Peters

Based on [Scott Chacon's Pro Git book](http://progit.org/book) and [Vincent Driessen's blog post](http://nvie.com/posts/a-successful-git-branching-model/).

# Overview

There is a central code repository that contains two main
branches with infinite lifetime:

* `master`
* `devel`

`master` is the stable branch. The current state of `master`
is always production-ready. Production environment runs on
the `master` branch.

`devel` is the integration branch with the latest delivered
development changes for the next release. Staging environment
and automated tests run on `devel`.

When source code in the `devel` branch reaches a stable
point and is ready to be released, all of the changes are
merged into `master` and then tagged with a release number.
When changes are merged into `master`, this is a new
production release by definition. 

## Task branches

Development does not happen on `devel` directly. Instead task branches
(also known as _feature_ or _topic_ branches) are used to
develop new features for or fix defects in the upcoming release.
Task branches keep task-related changes self-contained and facilitate
reviewing.

Task branches branch off from and track `devel`. They are shared if multiple
developers work on the same task, otherwise local.

`devel` changes are regularly merged into task branches, either
by `rebase` if the merge is trivial (a fast-forward that does not
introduce conflicts) or by real `merge` otherwise.

When a task is finished, it is first reviewed and then merged back into `devel`.
The merge is always explicitly recorded (i.e. `--no-ff` is used).

## Hotfix branches

When a defect that must be repaired immediately is discovered in the
production release, a hotfix branch is directly branched off from `master`.

When the fix is finished, the hotfix branch needs to be merged back both
into `master` and `devel`. The merge to `master` is always explicitly recorded
(i.e. `--no-ff` is used). However, `devel` can be either rebased on or merge the changes from master
(if the rebase does not change history and break developers' cloned repositories)
or the hotfix branch can be explicitly merged.

Hotfix branches are usually local.

## Release branches

Release branches are branched from `devel` after it is deemed suitable for production and
the team has done a final review of the prospective changes. The branch contains
finishing touches related to release management: incrementing the version number,
packaging and documentation updates etc.

As with hotfix branches above, when the release branch is finished, it needs to be merged
back both into `master` and `devel`. Similar considerations apply.

After the merge, the version is tagged on `master`. See the [Semantic Versioning Specification](http://semver.org/)
for the recommended tagging format.

# Reference

This section contains command reference for working with **git** according to the principles outlined above.

Additionally, you should explore using `git stash` on your own.

## Recommended git settings

```sh
# Global settings
git config --global color.ui true
git config --global alias.hist 'log --graph --date=short --pretty=format:"%h %ad | %s%d [%an]"'
git config --global alias.lg "log --graph --abbrev-commit --color --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset'"
git config --global alias.undo-commit 'reset --soft HEAD^'
git config --global alias.deleteless-diff 'diff -M --diff-filter=ACMRTUXB'
# git config --global core.whitespace "trailing-space,space-before-tab" # enabled by default
git config --global apply.whitespace "fix"
git config --global merge.tool meld # or kdiff3
git config --global mergetool.prompt false
git config --global push.default simple
# git config --global mergetool.keepBackup false # does not preserve .orig files with conflict markers

# In essence, the following can be repo-specific as well
git config --global branch.autosetupmerge true
git config --global branch.autosetuprebase always # use rebase when pulling

# Repo-specific settings
git config branch.devel.mergeoptions '--no-ff'
git config branch.master.mergeoptions '--no-ff'
```

Additionally, [consistent](https://help.github.com/articles/dealing-with-line-endings/) [CRLF handling](http://adaptivepatchwork.com/2012/03/01/mind-the-end-of-your-line/) is essential, but depends on the project conventions.

### Windows-specific settings

If the project is Windows-only or you need to adapt to CRLF-land, use CRLF throughout:

```sh
git config core.autocrlf false
git config core.safecrlf true # or 'warn'
git config core.whitespace cr-at-eol
```

Or, even better, use a `.gitattributes` file in the root of the repository, see the [recommendation from Daniel Jomphe at StackOverflow](http://stackoverflow.com/a/10855862).

Avoid problems with file name cases:

```sh
git config core.ignorecase true
```

Use either _TortoiseMerge_, _WinMerge_, _KDiff3_ or _P4Merge_. _P4Merge_ can be downloaded from [Perforce Downloads](http://www.perforce.com/perforce/downloads/platform.html). All these tools need a wrapper script that does argument substitution for `/dev/null`. Paste this to a _Git Bash_ shell to automatically create that script:

```sh
mkdir -p ~/bin
cat <<'EOF' > ~/bin/p4mergetool.sh
#!/bin/bash
NULL="$TMP/p4merge.NULL" && touch "$NULL"

ARGS=()
for arg in "$@"; do { [[ "$arg" == "/dev/null" ]] && arg="$NULL"; ARGS+=("$arg"); } done

p4merge "${ARGS[@]}"

rm -f "$NULL"
EOF
```

If you have a recent _Git_, then configuring _P4Merge_ to be the default for `git difftool` and `git mergetool` is quite straightforward:

```sh
git config --global merge.tool p4merge
git config --global mergetool.p4merge.path p4mergetool.sh # assume ~/bin is in PATH
```

For _KDiff3_, first add `C:\Program Files\KDiff3` to system path, then run
```sh
git config --global merge.tool kdiff3

# * you may need to specify KDiff3 path explicitly:
# git config --global meregtool.kdiff3.path "C:/Program Files/KDiff3/kdiff3.exe"

# * you may need to use the shell script above:
# git config --global mergetool.kdiff3.path kdiff3mergetool.sh # change the above sample for kdiff3
```

Similar guidelines apply for _TortoiseMerge_.

Configuring _WinMerge_ is more involved, so that is not covered here.

## Setting up

```sh
git clone git@host:project.git
cd project
... apply settings as above ...
git checkout --track origin/devel
```

## Everyday work on a task branch

```sh
git checkout -b task-1 devel
... work ...
git diff # review
git add foo
git commit -m "Changed foo."
# or use `git commit -am` to autocommit all changed files
git push --set-upstream origin task-1 # share with others
... others change task-1 and push ...
git pull --rebase
... devel has changed upstream ...
git checkout devel
git pull --rebase
# if rebase fails, use git rebase --abort and git merge origin/devel
git checkout task-1
git rebase devel # NB! use merge if non-fast-forward or if it is important to mark that merge has occurred
```

When the task is done and has been reviewed, merge it to `devel` and delete it if it is no longer needed

```sh
git diff devel # review while on task-1
git checkout devel
git merge --no-ff task-1 # always generate a merge commit

git branch -d task-1
git push origin :task-1
```

## Branching

Create a local branch `task-1` and share it (by creating a remote branch)

```sh
git checkout -b task-1 devel
git push --set-upstream origin task-1
```

Create a local branch `task-2` that tracks an existing remote branch

```sh
git fetch origin # refresh branch list
git checkout --track origin/task-2
# or just `git checkout task-2` in git since version 1.7.x
```

Create a local branch `task-3` from uncommitted changes in the checkout

```sh
git stash
git stash branch task-3
```

Clean up the list of remote branches (retain only the ones that still exist)

```sh
git remote prune origin
```

Pull changes from the central repository into the current branch (note that `--rebase` is used to avoid polluting the timeline with unnecessary micro-merges)

```sh
git pull --rebase # optionally with remote and branchname, e.g. origin devel
```

Delete the shared branch `task-1`

```sh
git checkout devel
git branch -d task-1
git push origin :task-1
```

## Diffs and history

Familiarize yourself with ancestry references

 * see [the Pro Git book](http://progit.org/book/ch6-1.html)
 * `HEAD~2` and `HEAD^^` both refer to the second ancestor of current head.

Use `log` or `hist` for examining history.

Use `show` to see the contents of a commit.

Use `git difftool` instead of plain `diff` when doing larger code reviews. Graphical tools are helpful.

Use `git diff devel` for ordinary task branch diffs (while on the task branch).

Changes in the topic branch only if `devel` has unmerged changes

```sh
git diff devel...
# equivalent to `git diff devel...HEAD`
```

Changes in local branch compared with remote branch

```sh
git diff  @{u}...
```

Changes in `devel` since the topic branch `task-1` was started off it

```sh
git diff task-1...devel
```

Detect renames and don't show deleted files

```sh
git deleteless-diff # alias for -M --diff-filter=ACMRTUXB, also explore --find-copies-harder -B -C
# Added (A), Copied (C), Deleted (D), Modified (M), Renamed (R), type changed (T),
# Unmerged (U), Unknown (X), pairing Broken (B)
```

Show a semantic tree state identifier, useful for labeling (like `svnversion`, only better)

```sh
git describe # also --all --dirty --long --abbrev=8
```

## Merging and rebasing

Use `rebase` only when it does not break other developers' history.

When merging to `devel` or `master`, use `--no-ff`

```sh
git checkout devel
git merge --no-ff task-1 # always generate a merge commit
```

If you know that the merge will be non-trivial, merge without committing and review the diff before the final commit

```sh
git merge --no-commit --no-ff task-1
# review changes now, amend as necessary
git commit
```

Undo a merge (works for rebase as well, but better use `--abort` as below)

```sh
git reset --hard ORIG_HEAD # or HEAD@{1}
```

If a rebase does not just work, it's easier to abort and do a merge instead

```sh
git rebase devel
# conflicts occur
git rebase --abort
git merge devel
```

When a merge conflict occurs and you want to use the upstream version of the file

```sh
git checkout --theirs filename # or --ours for the version in current branch
git add filename
```

Graphical merge tools, especially `meld`, make merge conflict resolution a pleasant experience

```sh
sudo apt-get install meld # or k3diff
git mergetool
```

## Committing and amending

Manually pick what will be committed

```sh
git add --patch
```

Abandon changes that have not been committed

```sh
git reset --hard # add origin/branchname to abandon changes in local branch
```

Interactively pick changes that will be abandoned

```sh
git checkout --patch
```

Unstage changes that have not been committed

```sh
git reset
```

Interactively pick changes that will be unstaged

```sh
git reset --patch
```

Undo last commit

```sh
git reset --soft HEAD^
```

Meld staged changes into the last commit

```sh
git commit --amend # use -a and -m as with ordinary `commit`
```

Extract specific files as they were in another commit

```sh
git checkout HEAD~2 -- path/to/file
```

Concatenate, remove, reorder or undo commits (**CAREFUL: rewrites history**)

```sh
git rebase --interactive HEAD~2 
```

Uncommit latest changes from a single file

```sh
git reset HEAD^ -- the-file
git commit --amend # commit other changes, but not the-file
```

Reverting (undoing a changeset with a new commit)

```sh
git revert HEAD^ # use --no-commit to avoid automatic commit
```

## Using the _reflog_

For undoing catastrophic mistakes (e.g. recovering lost commits), git keeps the _reflog_, a journal of repository states and actions that change the state. Any state that is stored in the reflog can be rolled back.

Find out the state identifier before the mistake:

```sh
git reflog
```

Roll back to that state - **be careful to switch to the right branch as well**.

```sh
# git checkout task-1 - if the state is on another branch
git reset --hard {{ref}} # where ref is the shasum or HEAD@\{NUMBER_FROM_REFLOG_HERE\} from reflog output
```

## Tagging

Create an annotated tag

```sh
git tag -a v1.1.1 -m "Tagged version 1.1.1"
```

Share it upstream

```sh
git push --tags
```

## Miscellany

Remove untracked files and directories

```sh
git clean -ndx # Don't actually remove anything, just show what would be done.
git clean -fdx # CAREFUL with this!
```

Let `git` do internal cleanup

```sh
git gc
```

Export a sub-path

```sh
find some-path -type f -print0 | xargs -0 git checkout-index -f --prefix=/some/other/path/
```

***

# Useful links

* [Short and sweet git and style guide from Copycopter](https://github.com/copycopter/style-guide)
* [The semi-official git book](http://book.git-scm.com/)
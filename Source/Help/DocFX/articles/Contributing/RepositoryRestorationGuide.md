# Repository Restoration Guide

## Safely restoring selected content from an archived branch after a major reset

**Purpose:** A reusable, step-by-step procedure for restoring selected
files, folders, or project areas from an archived Git branch into a
newer repository baseline without reverting the repository as a whole.

This guide is intended for the Krypton-Suite Standard-Toolkit
repository, but the Git procedures are broadly applicable to other
repositories.

------------------------------------------------------------------------

## 1. Understand the restoration scenario

A repository may undergo a major reset, rewrite, release-baseline
change, or branch replacement. Older work may still be valuable, so the
previous state is retained in an archive branch.

The goal is usually **selective restoration**:

-   Keep the new `master` branch as the starting point.
-   Retrieve only the required files or directories from the archived
    branch.
-   Review the differences before accepting them.
-   Commit the restored content on a new working branch.
-   Push that branch and open a pull request against the new `master`.

This is different from reverting the reset or merging the entire
archived branch. A whole-branch merge may reintroduce obsolete history,
unrelated changes, or content that was deliberately removed.

### Key principle

> Restore content from the archive; do not make the new baseline inherit
> the archive's entire history unless that is explicitly intended.

The archive is a source of files, not automatically a branch that should
be merged back into the new development line.

------------------------------------------------------------------------

## 2. Important Git concepts

  -----------------------------------------------------------------------
  Term                                Meaning in this workflow
  ----------------------------------- -----------------------------------
  `origin`                            The conventional name for the
                                      remote repository, usually GitHub.

  `origin/master`                     Your locally cached view of the
                                      remote `master` branch, updated by
                                      `git fetch`.

  Archive branch                      A branch preserving the repository
                                      state before the reset.

  Working branch                      A new branch created from the
                                      current remote `master` for the
                                      restoration work.

  Restore source                      The archive branch or commit from
                                      which files are retrieved.

  Target baseline                     The current `origin/master` commit
                                      on which the restoration branch
                                      should be based.

  Non-fast-forward rejection          A push rejection indicating that
                                      the remote branch has commits not
                                      contained in the local branch.
  -----------------------------------------------------------------------

### Why `git fetch` matters

`git fetch origin` updates remote-tracking references without merging
anything into your current branch. It is a safe way to refresh your
knowledge of the remote repository before starting.

### Why `git pull` is not the right first step

`git pull` fetches and then integrates changes into the current branch.
If your local branch has unusual or stale ancestry, that integration may
create a merge or reintroduce history you did not intend to bring back.

For a restoration branch, explicitly create the branch from the current
remote baseline instead.

------------------------------------------------------------------------

## 3. Preparation and safety checks

Before changing anything:

1.  Open PowerShell in the local repository directory.
2.  Confirm that the directory is the intended repository.
3.  Check for uncommitted changes.
4.  Fetch the latest remote references.
5.  Identify the exact target baseline and archive branch.
6.  Ensure that the archive branch is available locally as a
    remote-tracking branch.

Example:

``` powershell
Set-Location "Z:\Development\Krypton\Standard-Toolkit"

git status
git remote -v
git fetch origin
git branch -a
```

Check the current branch and working tree:

``` powershell
git branch --show-current
git status --short
```

If `git status` shows local modifications, do not blindly overwrite
them. Either commit the work, stash it, or move it to a separate branch
before proceeding.

To stash tracked and untracked changes:

``` powershell
git stash push --include-untracked -m "Work in progress before restoration"
```

To inspect stashes later:

``` powershell
git stash list
```

Do not use `git reset --hard`, `git clean -fd`, or similar destructive
commands as routine preparation steps. They can discard local work.

------------------------------------------------------------------------

## 4. Identify the correct target and archive branches

List local and remote branches:

``` powershell
git branch -a
```

Confirm the latest remote `master` commit:

``` powershell
git log -1 --oneline origin/master
```

Confirm the archive branch's latest commit:

``` powershell
git log -1 --oneline origin/archive/master-before-reset
```

Replace `archive/master-before-reset` with the actual archive branch
name.

If you know the expected commit IDs, verify them:

``` powershell
git show --no-patch --format=fuller origin/master
git show --no-patch --format=fuller origin/archive/master-before-reset
```

This is particularly important after a branch reset. A local branch
named `master` may still point to the old history even though the remote
`master` now points to a new baseline.

**Do not assume that your local `master` is current.** Use
`origin/master` after fetching when establishing the restoration branch.

------------------------------------------------------------------------

## 5. Create a clean restoration branch from the new baseline

Create the working branch directly from the current remote `master`.

``` powershell
git switch -c restore-selected-content origin/master
```

If a local branch with that name already exists and you are certain it
contains no work that must be preserved, you can recreate it with:

``` powershell
git switch -C restore-selected-content origin/master
```

`-C` resets the named local branch to the specified starting point. Use
it carefully: it can move the local branch away from commits that were
previously on it.

Verify the result:

``` powershell
git status -sb
git log -1 --oneline
git merge-base HEAD origin/master
```

The branch should be based on the current `origin/master`. The latest
commit should match the target baseline before you make restoration
changes.

### If the local branch name is already in use

If you need to preserve an existing local branch, choose a new name
rather than resetting it. For example:

``` powershell
git switch -c restore-selected-content-v2 origin/master
```

A clear, unique branch name is safer than reusing a name associated with
stale work.

------------------------------------------------------------------------

## 6. Compare the archive with the new baseline

Before restoring anything, inspect what differs between the target
baseline and the archive.

To list changed paths:

``` powershell
git diff --name-status origin/master origin/archive/master-before-reset
```

To compare a particular project area:

``` powershell
git diff --name-status origin/master origin/archive/master-before-reset -- "Source/Path/To/Area"
```

To see a summary of the differences:

``` powershell
git diff --stat origin/master origin/archive/master-before-reset -- "Source/Path/To/Area"
```

To inspect the actual patch:

``` powershell
git diff origin/master origin/archive/master-before-reset -- "Source/Path/To/Area"
```

The `--` separates Git revision arguments from path arguments. Include
it when specifying paths.

### Understand the name-status output

Common status codes include:

  Status   Meaning
  -------- ------------------------------------------------
  `A`      Added in the archive relative to the target.
  `M`      Modified.
  `D`      Deleted in the archive relative to the target.
  `R`      Detected rename.
  `C`      Detected copy.

A deletion deserves particular attention. Restoring from an archive can
remove a file that exists in the new baseline if that file was deleted
in the archive. Confirm that this is intended.

### Review the scope before proceeding

Ask:

-   Is this project area still part of the current product architecture?
-   Have its dependencies, namespaces, APIs, or target frameworks
    changed?
-   Were files intentionally removed during the reset?
-   Does the archive contain generated, obsolete, or machine-specific
    files?
-   Are there new files in the current baseline that must be retained?
-   Does the restoration depend on other archived components that are
    not included in the proposed scope?

Do not assume that every archived file is suitable for the new baseline
simply because it compiled previously.

------------------------------------------------------------------------

## 7. Restore selected files or directories

Once the scope is understood, restore only the paths that are required.

### Recommended method: restore into the working tree and staging area

``` powershell
git restore --source=origin/archive/master-before-reset --staged --worktree -- "Source/Path/To/Area"
```

You can specify multiple paths:

``` powershell
git restore --source=origin/archive/master-before-reset --staged --worktree -- `
    "Source/Path/One" `
    "Source/Path/Two" `
    "Source/AnotherFile.cs"
```

This takes the selected paths from the archive and places them in both
the index (staging area) and working tree.

**Important:** This replaces the selected paths in your working branch
with their archived versions. It does not merge the file contents
intelligently with the current versions.

If you need to preserve some current-baseline changes, restore
individual files or smaller subdirectories instead of an entire large
directory.

### Restore without staging first

If you prefer to inspect the restored files before staging them:

``` powershell
git restore --source=origin/archive/master-before-reset --worktree -- "Source/Path/To/Area"
```

Then review the changes and stage only the intended files:

``` powershell
git add -- "Source/Path/To/Area"
```

### Restore a single file

``` powershell
git restore --source=origin/archive/master-before-reset --worktree -- "Source/Path/FileName.cs"
```

### Restore a file from a specific archived commit

If the archive branch has moved, or you want a precisely identified
historical version, use a commit ID:

``` powershell
git restore --source=<ARCHIVE_COMMIT_ID> --worktree -- "Source/Path/FileName.cs"
```

Record the archive branch and commit ID used for the restoration. This
makes the work reproducible.

------------------------------------------------------------------------

## 8. Review the restored content carefully

Do not commit immediately after restoring.

First inspect the working tree:

``` powershell
git status --short
git diff --stat
git diff --name-status
```

If the restoration was staged, inspect the staged changes:

``` powershell
git diff --cached --stat
git diff --cached --name-status
git diff --cached
```

If you restored without staging, inspect the unstaged changes:

``` powershell
git diff
```

### Check for unexpected files and naming issues

Pay attention to:

-   Unexpected deletions or additions.
-   Renames that may actually be delete-and-add operations.
-   Duplicate files or duplicate types.
-   Files with unusual Unicode characters in their names.
-   Trailing spaces or unusual line endings.
-   Accidentally restored build output, caches, temporary files, or
    user-specific configuration.
-   Changes to project files that may affect package references, target
    frameworks, build order, or project inclusion.

PowerShell can show file names in a directory:

``` powershell
Get-ChildItem -LiteralPath "Source/Path/To/Area" -Force |
    Select-Object Name, FullName
```

For a more detailed Git view of unusual paths:

``` powershell
git status --short
git diff --cached --name-only
```

If a path looks suspicious, inspect its exact spelling rather than
assuming it is an ordinary filename.

### Compare individual files

For a particular file:

``` powershell
git diff origin/master origin/archive/master-before-reset -- "Source/Path/FileName.cs"
```

This shows how the archived file differs from the new baseline.

### Unstage or discard an accidental restoration

If you staged a file accidentally but want to keep its working-tree
content:

``` powershell
git restore --staged -- "Source/Path/FileName.cs"
```

If you want to discard the local change and return to the current branch
version:

``` powershell
git restore --worktree -- "Source/Path/FileName.cs"
```

Be careful: the second command discards modifications to that file.

------------------------------------------------------------------------

## 9. Resolve conflicts between old and new implementations

An archived implementation may not fit the current architecture.

Examples include:

-   A type moved to another assembly or namespace.
-   A public API that has changed.
-   A dependency that is no longer used.
-   A project file that now targets different frameworks.
-   A shared resource or helper that has been relocated.
-   A newer implementation that supersedes the archived one.

In these cases, do not simply overwrite the current implementation and
hope the build catches everything.

Instead:

1.  Identify the current implementation and its dependencies.
2.  Compare it with the archived implementation.
3.  Determine which behaviour is still required.
4.  Port the necessary behaviour into the current architecture.
5.  Retain current-baseline changes that are still valid.
6.  Add or update tests where appropriate.
7.  Document any intentional differences from the archived version.

A selective restore is a starting point for integration, not proof that
the old code is compatible.

------------------------------------------------------------------------

## 10. Validate the restoration

Validation should match the scope of the restored content.

At minimum:

1.  Build the affected project or solution.
2.  Run relevant automated tests.
3.  Check all supported target frameworks.
4.  Check for compiler warnings and errors introduced by the
    restoration.
5.  Review public API or compatibility implications.
6.  Confirm that unrelated projects still build.

For a multi-targeted .NET project, do not validate only the newest
target framework if the repository supports older frameworks too.

Typical commands (adjust project and configuration names to the
repository):

``` powershell
dotnet restore "Path\To\Project.csproj"
dotnet build "Path\To\Project.csproj" --no-restore
dotnet test "Path\To\TestProject.csproj"
```

If the repository uses a solution-level build or custom build scripts,
use the documented project workflow.

Record:

-   Commands executed.
-   Target frameworks tested.
-   Tests passed or failed.
-   Known failures that predate the restoration.
-   Any validation that could not be performed.

Do not describe a restoration as fully validated if only a partial build
was completed.

------------------------------------------------------------------------

## 11. Stage and commit the restoration

If the files were restored with `--staged`, they may already be staged.
Check:

``` powershell
git status
git diff --cached --stat
```

If you restored without staging, add the intended paths:

``` powershell
git add -- "Source/Path/To/Area"
```

Review the exact staged changes one final time:

``` powershell
git diff --cached --check
git diff --cached --stat
git diff --cached --name-status
```

`git diff --cached --check` helps identify whitespace errors.

Commit with a clear message:

``` powershell
git commit -m "Restore selected repository content from archive"
```

A good commit message should describe the restored area and intent.
Avoid vague messages such as `Fix`, `Update`, or `Restore files`.

After committing:

``` powershell
git status -sb
git log -1 --oneline
```

The working tree should be clean unless you deliberately have additional
uncommitted work.

------------------------------------------------------------------------

## 12. Push the working branch

Before pushing, refresh remote references:

``` powershell
git fetch origin
```

Push the new branch and set its upstream:

``` powershell
git push -u origin restore-selected-content
```

Replace the branch name with the one you created.

### If the push is rejected as non-fast-forward

A message such as:

``` text
! [rejected] restore-selected-content -> restore-selected-content (non-fast-forward)
```

usually means a remote branch with that name already exists and contains
commits that your local branch does not have.

This can happen when:

-   The remote branch is left over from earlier work.
-   A local branch was recreated from the new `origin/master`.
-   The remote branch still points to the old pre-reset history.
-   The local and remote branches now have unrelated or divergent
    ancestry.

**Do not immediately pull, merge, rebase, or force-push.** First inspect
the remote branch:

``` powershell
git fetch origin
git log --oneline --graph --decorate --all -30
git status -sb
```

Check whether the remote branch exists:

``` powershell
git ls-remote --heads origin restore-selected-content
```

If the remote branch is an old branch that you do not intend to update,
leave it untouched and use a fresh branch name.

For example, rename the local branch:

``` powershell
git branch -m restore-selected-content-v2
```

Then push the new name:

``` powershell
git push -u origin restore-selected-content-v2
```

This avoids overwriting the existing remote branch and avoids merging
stale history into the restoration work.

### When should a force push be considered?

A force push can overwrite remote history. It should not be the routine
solution to a branch-name collision, particularly when the remote branch
may contain valuable work.

Only consider it when all of the following are true:

-   You have confirmed exactly what is on the remote branch.
-   The branch is yours to replace.
-   Its existing commits are no longer required.
-   The repository's branch policies permit the operation.
-   The team has explicitly agreed to the replacement.

If a history rewrite is genuinely required, `--force-with-lease` is
generally safer than `--force`, but it is still a history-rewriting
operation and must be used deliberately.

------------------------------------------------------------------------

## 13. Open and review the pull request

Once the new branch has been pushed:

1.  Open the repository on GitHub.
2.  Create a pull request.
3.  Set the base to the current `master`.
4.  Set the compare branch to your new restoration branch.
5.  Confirm that the pull request contains only the intended
    restoration.
6.  Review the changed-file list and diff.
7.  Include the source archive branch and commit in the pull request
    description.
8.  Include build and test results.
9.  Explain any files intentionally omitted or adapted.

A typical comparison URL has this form:

``` text
https://github.com/OWNER/REPOSITORY/compare/master...restore-selected-content
```

Replace the owner, repository, and branch names as appropriate.

### Suggested pull request description

``` markdown
## Summary

Restores selected repository content from the archived branch into the current master baseline.

## Source

- Archive branch: `archive/master-before-reset`
- Archive commit: `<ARCHIVE_COMMIT_ID>`
- Target baseline: `<TARGET_MASTER_COMMIT_ID>`

## Scope

- <Describe the restored project area>
- <List any intentionally excluded areas>

## Compatibility and integration

- <Describe adaptations made for the current architecture>
- <Describe dependencies or API changes reviewed>

## Validation

- [ ] Relevant project builds
- [ ] Supported target frameworks checked
- [ ] Relevant automated tests pass
- [ ] Changed files reviewed
- [ ] No unintended changes included

## Notes

- <Document known limitations or follow-up work>
```

------------------------------------------------------------------------

## 14. Common mistakes and how to avoid them

  -----------------------------------------------------------------------
  Mistake                 Why it is risky         Safer approach
  ----------------------- ----------------------- -----------------------
  Creating the            It may retain the old   Fetch and branch from
  restoration branch from history rather than the `origin/master`.
  a stale local `master`  new baseline.           

  Assuming `git pull`     It may integrate        Explicitly create a
  will correct the branch unwanted history or     clean branch from
                          create a merge.         `origin/master`.

  Merging the entire      It may reintroduce      Restore only the
  archive branch          unrelated or obsolete   required paths.
                          content.                

  Restoring a whole large It may overwrite        Compare first and
  directory without       current files or        restore the smallest
  reviewing it            reintroduce deletions.  sensible scope.

  Committing immediately  Accidental deletions or Inspect staged and
  after `git restore`     unrelated changes may   unstaged diffs first.
                          be included.            

  Force-pushing after a   It may overwrite        Use a new branch name
  rejection               another branch's work.  when the remote name is
                                                  occupied.

  Treating a successful   Other target frameworks Validate all relevant
  build as complete       or tests may still      targets and test
  validation              fail.                   suites.

  Assuming archived code  The current             Review dependencies and
  is compatible           architecture may have   adapt the code where
                          changed.                necessary.

  Using destructive       Local work can be       Check status and
  cleanup commands        permanently lost.       preserve work before
  casually                                        cleanup.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Useful command reference

### Refresh and inspect

``` powershell
git fetch origin
git status -sb
git branch -a
git log -1 --oneline origin/master
git log -1 --oneline origin/archive/master-before-reset
```

### Create a branch from the current remote baseline

``` powershell
git switch -c restore-selected-content origin/master
```

### Compare archive and target

``` powershell
git diff --name-status origin/master origin/archive/master-before-reset
git diff --stat origin/master origin/archive/master-before-reset -- "Source/Path"
git diff origin/master origin/archive/master-before-reset -- "Source/Path"
```

### Restore selected content

``` powershell
git restore --source=origin/archive/master-before-reset --staged --worktree -- "Source/Path"
```

### Review

``` powershell
git status --short
git diff --cached --check
git diff --cached --stat
git diff --cached --name-status
git diff --cached
```

### Commit and push

``` powershell
git commit -m "Restore selected repository content from archive"
git fetch origin
git push -u origin restore-selected-content
```

### Resolve an occupied remote branch name safely

``` powershell
git branch -m restore-selected-content-v2
git push -u origin restore-selected-content-v2
```

------------------------------------------------------------------------

## 16. Recommended end-to-end procedure

For most selective restoration tasks, this is the safest repeatable
sequence:

``` powershell
# 1. Open the repository
Set-Location "Z:\Development\Krypton\Standard-Toolkit"

# 2. Check for local work and refresh remote references
git status
git fetch origin

# 3. Confirm the target and archive commits
git log -1 --oneline origin/master
git log -1 --oneline origin/archive/master-before-reset

# 4. Create a clean branch from the current remote master
git switch -c restore-selected-content origin/master

# 5. Compare the required area before restoring
git diff --name-status origin/master origin/archive/master-before-reset -- "Source/Path"

# 6. Restore only the approved paths
git restore --source=origin/archive/master-before-reset --staged --worktree -- "Source/Path"

# 7. Review the complete staged change
git status --short
git diff --cached --check
git diff --cached --stat
git diff --cached --name-status
git diff --cached

# 8. Build and test the affected components
# Run the appropriate repository-specific validation commands.

# 9. Commit
git commit -m "Restore selected repository content from archive"

# 10. Confirm the branch is clean and push it
git status -sb
git fetch origin
git push -u origin restore-selected-content
```

If step 10 reports a non-fast-forward rejection because the remote
branch name is already occupied by old work, do not pull or force-push
automatically. Rename the local branch to a fresh name and push that
instead.

------------------------------------------------------------------------

## 17. Final checklist

Before considering the restoration complete:

-   [ ] The archive branch and source commit were identified.
-   [ ] The current remote `master` baseline was fetched and verified.
-   [ ] The restoration branch was created from `origin/master`.
-   [ ] The archive-to-baseline differences were reviewed.
-   [ ] Only the intended paths were restored.
-   [ ] Current-baseline changes were not unintentionally overwritten.
-   [ ] Unexpected deletions, renames, and unusual filenames were
    investigated.
-   [ ] Compatibility with the current architecture was reviewed.
-   [ ] Relevant builds and tests were run.
-   [ ] The staged diff was checked before committing.
-   [ ] The restoration was committed on the dedicated working branch.
-   [ ] The branch was pushed without overwriting unrelated remote
    history.
-   [ ] The pull request targets the current `master`.
-   [ ] The pull request documents the archive source and validation
    results.

------------------------------------------------------------------------

## 18. Closing guidance

The safest restoration is a controlled, reviewable transfer of selected
content from a known historical source into a known current baseline.

Keep the new baseline authoritative, use the archive only as the source
for the content you need, and make the restoration in a dedicated
branch. Compare before restoring, inspect before committing, validate
before opening the pull request, and avoid force-pushing when a fresh
branch name will solve the problem.

That process makes future restorations easier to audit, easier to
review, and much less likely to disturb the repository's post-reset
history.

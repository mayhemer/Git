## Config
```bash
git config --global alias.subinitfull 'submodule update --init --recursive --force --jobs 12'
git config --global alias.subinitshallow 'submodule update --init --recursive --force --jobs 12 --depth 1'

git config --global --unset alias.xyz
```

## Current commit
```bash
git rev-parse HEAD
```

## Stash magic
```bash
git stash list
git checkout stash@{2} -- Path/To/File.ext
```

## Need to be done after checkout of a repo with submodules
```bash
git submodule init
git submodule update --init
# or, to replace according cursors
git submodule update --init --force
git submodule update --init -- Path/To/Subrepo
# first load speeded up, when you don't need to travel accross commits
    # depth can be more, if the server doesn't allow the wanted commit to checkout from instead
    # jobs parallelize the process
git submodule update --init --force --recursive --depth 1 --jobs 8

# to unshallow for a specific branch switch/checkout:
cd submodule/
git remote set-branches --add origin {branch-name}
git fetch --unshallow origin {branch-name}
git switch {branch-name}
```

## Resolving submodule cursor merge conflict
```bash
git reset HEAD path/to/submodule # !!! Needs staging again!
# this will NOT checkout HEAD, it will keep the subby where it is, just resolves the conflict
```

## Fixup an ascendant, missing e.g. submodule cursor change
```bash
# There's a low-risk, mostly-automatic way to do "amend commit X and rebase its descendants on top of it" — git commit --fixup + rebase -i --autosquash. It's safe here specifically because we confirmed no commit between <commit-to-fix> and HEAD touches the-submodule, so there's no second conflict waiting for you on replay.

# 1. Turn your currently-staged the-submodule bump into a fixup commit for <commit-to-fix>
git commit --fixup=<commit-to-fix>

# 2. Autosquash: Git reorders the fixup right after its target and folds it in,
#    then replays everything after that automatically.
git rebase -i --autosquash <commit-to-fix>^
#   (an editor opens pre-populated with the fixup already moved into place —
#    just save/close, no manual edits needed)
```

## Add a submodule from Repo/Branch
```bash
git submodule add -b Branch https://dev.azure.com/Org/Proj/_git/Repo 
```

## Remove a submodule
```bash
git submodule deinit PathTo/Submodule
git rm PathTo/Submodule
rm -rf .git/modules/{path-to-submodule}
git config --remove-section submodule.{path-to-submodule}.
```

## Rebase remote
```bash
git switch MyBranchIWantToRebase
git rebase TargetBranchToRebaseOnto
git push origin --force # pushes my changes, dangerous: overrides other's changes, not for coop
git push origin --force +MyBranchIWantToRebase # as above, with specifying which branch to push to

# Or automated:
git push origin --force +$(git branch --show-current) 
```

## Rename pushed commit on master
```bash
git commit --amend -m "New message"
git push origin master -f
```

## select the my/theirs version for merge
-- when rebasing my branch on `main`, local/remote are backwards!
```bash
git checkout --theirs FILE # my changes on my Dev_XX branch
git checkout --ours FILE # changes on Development
git add FILE
```

## Restart/undo conflict resolution in a single file
```bash
git checkout --merge FILE
```

## Restore local changes
```bash
git checkout .
git clean # this will delete new files...
```

## Rebase sub-branch
```bash
git rebase --onto TARGET PARENT CHILD
```

## Cherry-pick
```
log of commits to copy from:
    333 <- last
    222
    111 <- first
    bbb <- based from
```
```bash
git switch TargetBranch
git cherry-pick bbb..333
git cherry-pick bbb..333 -n # to not commit the changes

# To cherry-pick whole BRANCH:
BRANCH=my/branch; git cherry-pick $(git merge-base master ${BRANCH})..${BRANCH}
# When it was not ever checked out:
BRANCH=origin/my/branch; git cherry-pick $(git merge-base master ${BRANCH})..${BRANCH}
```

## Bisect
https://stackoverflow.com/questions/5638211/how-do-you-get-git-bisect-to-ignore-merged-branches
```bash
git bisect start --first-parent  # to don't travel branch individual commits, but only the merge's parent
git bisect bad                   # Current version is bad
git bisect good v2.6.13-rc2      # v2.6.13-rc2 is known to be good
... then it checkout automatically and you say good/bad
git bisect reset                 # to end it
```

## To revert changes introduced by commit
https://git-scm.com/docs/git-revert
```bash
git revert <commit-B-SHA>
git revert -n <commit-B-SHA> # for no commit
# ... to undo changes on a single file or directory from commit B, but retain them in the staged
git checkout <commit-B-SHA> <file>
```

## Change origin/remote
```bash
git remote get-url "origin"   # to check
git remote set-url "origin" git@github.com:User/UserRepo.git
```

## Rename case only on macOS
```bash
git config core.ignorecase false
git rm -r --cached .
git add .
git commit -m "Fix case-only file renames"
git config core.ignorecase true #revert to macOS default
```

## Alias definition
```bash
git config --global alias.co checkout
```

## Squashed diff inside vscode
```bash
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
# just show files
git diff --stat "$1" HEAD
# open in vscode
git difftool -M -C -y <base-commit> HEAD
git difftool -M -C -y <base-commit> HEAD -- <file/path>
```

## Single diff of the current branch to its base
```bash
git diff $(git merge-base master HEAD) HEAD
```

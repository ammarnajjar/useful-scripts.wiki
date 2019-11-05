## Few git related commands I use regularly:

- check if in a git repo:

  ```bash
  git rev-parse --is-inside-work-tree
  ```
  use in a script:

  ```bash
   if [ "$(git rev-parse --is-inside-work-tree 2>/dev/null)" == "true" ]; then echo "Git repo"; else echo "No Git repo"; fi
  ```

- get current branch name:

  ```bash
  git rev-parse --abbrev-ref HEAD
  ```

- fetch, delete local branches which does not exist on remote, reset to the matching remote branch:

  ```bash
  git fetch --prune && git reset --hard origin/$(git rev-parse --abbrev-ref HEAD)
  ```

- git pretty logs:

  ```bash
  log --graph --decorate --pretty=oneline --abbrev-commit --all
  ```
- show commits that changed a specific file:

  ```bash
  git log --follow [file-path]
  ```

- show names of changed files (works with `git show` as well):

  ```bash
  git log --name-only
  ```

- show names and status of changed files (works with `git show` as well):

  ```bash
  git log --name-status
  ```

- search a specific path history for differences whose patch text contains added/removed lines that match a regex:

  ```bash
  git log -G [regex-here] -- [path]
  ```

- alias to switch to the first branch matched by name (grep-checkout):

  ```bash
  git config --global alias.gco '!sh -c "git branch -a | grep -v remotes | grep -e $1 | xargs git checkout"'
  ```

- open last commited files:

  ```bash
  git diff-tree --name-only --no-commit-id -r HEAD | xargs vim -p
  ```

- create patch from diff:

  ```bash
  git diff HEAD^ > my.patch
  ```
- merge dry-run (works for octopus merge):
  ```bash
  git merge --no-ff --no-commit [source-branchs] && echo $?; git merge --abort 2>/dev/null
  ```
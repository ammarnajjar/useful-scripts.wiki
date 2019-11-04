- check if file exists (directory with `-d`):
  ```bash
  if [ -f [file_path] ]; then
    echo "It's there!"
  fi
  ```
- source a file if exists:
  ```bash
  [ -f [file_path] ] && . [file_path]
  ```
- check if a string contains a sub-string: 
  ```bash
  string='My long string'
  if [[ $string == *"My long"* ]]; then
    echo "It's there!"
  fi
  ```
- source a function to be available globally, and call it directly only if script file is called:
  ```bash
  # script.sh
  function callMe() {
    echo "called"
  }
  if [[ "$(basename -- "$0")" == "script.sh" ]]; then
    callMe
  fi
  ```

- find recursively ignoring specific tree (e.g. venv):
  ```bash
  find * -path '*/\.*' -prune -o -path 'venv/**' -type f -print -o -type l -print 2>/dev/null
  ```

- [ag](https://github.com/ggreer/the_silver_searcher) recursively ignoring specific tree (e.g. venv):
  ```bash
  ag --hidden --ignore .git --ignore venv/ -g ""
  ```

- sort and remove duplicates from `PATH` entries:
  ```bash
  export PATH=$(echo -n $PATH | awk -v RS=: '{print}' | sort -r | awk '!($0 in a) {a[$0]; printf("%s%s", length(a) > 1 ? ":" :"", $0)}')
  ```

- backup file with time-stamp (preserves structure and attributes):
  ```bash
  function bk() {
     cp -a "$1" "$1_$(date +%Y%m%d_%H%M%S)"
  }

- check exit code:
  ```bash
  echo $?
  ```

- sync and replace (with `--delete`):
  ```bash
  rsync -azvhH --delete [source] [target]
  rsync --archive --compress --verbose --human-readable --hard-links --delete [source] [target]
  ```
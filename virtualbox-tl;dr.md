### Work with headless virtualbox

- start a headless VM:
  ```bash
  VBoxManage startvm [vm-name] --type headless
  ```

- stop a VM:
  ```bash
  VBoxManage controlvm [vm-name] poweroff
  ```
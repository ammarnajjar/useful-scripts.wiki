## `kubectl` commands I use regularly:

- get pods in a name space which are related to a specifig config file:

  ```bash
  kubectl get pods -n [namespace] -o json -f [config.yml]
  ```

- access a specific pod:

  ```bash
  kubectl -n [namespace] exec -it [podname] -- /bin/bash
  ```

- port forward a specific service:

  ```bash
  kubectl port-forward -n [namespace] service/[service_name]:8001,8001
  ```

- get available contexts:

  ```bash
  kubectl config get-contexts
  ```

- use a specific context:

  ```bash
  kubectl config use-context [context-name]
  ```

- get logs from a pod:

  ```bash
  kubectl log [podname]
  ```

- delete all services and pods:

  ```bash
  kubectl delete pods,services --all
  ```

- remove all context related data:

  ```bash
  kubectl drain [context-name] --delete-local-data --force --ignore-daemonsets
  ```

- proxy cluster UI:
  ```bash
  kubectl proxy --port 3100
  ```

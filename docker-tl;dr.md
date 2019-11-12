## `docker` commands I use regularly:

- kill all running containers:

  ```bash
  docker kill $(docker ps -q)
  ```

- remove all stopped containers:

  ```bash
  docker rm $(docker ps --all -q)
  ```

- build an image and run directly:
  ```bash
  docker build --rm -t test:test . && docker run --rm -d -p [local-port]:[container-port] --name test test:test
  ```

- get logs of a running/stopped container:
  ```bash
  docker logs [container-name]  # add -t for --timestamps , -f for --follow 
  ```

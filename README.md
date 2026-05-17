## Installation Guidelines-

- Clone this repository
- Start the Docker Desktop
- Open Git Bash
- ```bash
    cd Harbor
  ```

- and then use the below command one by one
  ```bash
   export MSYS_NO_PATHCONV=1
  ```

  ```bash
   ./install.sh
  ```

- and then check by the below commands in docker images and container is available or not
  ```bash
   docker images
  ```
  ```bash
   docker ps
  ```

  and then use accordingly

<br/>

---

### If it is still not work then do this

- Close Docker Desktop app and again open Docker Desktop
- then just open Powershell and use below commands

  ```bash
   docker system prune -a --volumes -f
  ```

  ```bash
   docker builder prune -a -f
  ```

  - And then again open git bash harbor folder and use the below commands

 ```bash
  export MSYS_NO_PATHCONV=1
 ```
 ```bash
  ./install.sh
```

- and then check by the below commands in docker images and container is available or not
  ```bash
   docker images
  ```
  ```bash
   docker ps
  ```

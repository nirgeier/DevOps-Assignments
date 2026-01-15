# Docker Questionnaire

## Docker CLI

:question: [CLI] 1. Which docker command will run a container in the background?

```
a. docker run -b alpine
b. docker run -d alpine
c. docker run -it alpine /bin/bash
d. docker run -it -d=false alpine
```
<details>
<summary>Solution</summary>

**`b. docker run -d alpine`**

</details>


:question: [CLI] 2. Which docker command will remove a docker container?

```
a. docker rm
b. docker rmi
c. docker stop
d. docker remove
```
<details>
<summary>Solution</summary>

**`a. docker rm`**

</details>


:question: [CLI] 3. Which docker command will "download" an image from the Registry?

```
a. docker install
b. docker pull
c. docker download
d. docker exec
```
<details>
<summary>Solution</summary>

**`b. docker pull`**

</details>


:question: [CLI] 4. Which docker command will display information about a docker image?

```
a. docker stats
b. docker summary
c. docker inspect
d. docker info
```
<details>
<summary>Solution</summary>

**`c. docker inspect`**

</details>


:question: [CLI] 5. Which command lists all running containers?

```
a. docker ps
b. docker list
c. docker containers
d. docker show
```
<details>
<summary>Solution</summary>

**`a. docker ps`**

</details>


:question: [CLI] 6. Which command lists all docker images?

```
a. docker images
b. docker list images
c. docker show images
d. docker ps images
```
<details>
<summary>Solution</summary>

**`a. docker images`**

</details>


:question: [CLI] 7. How to stop a running container?

```
a. docker stop <container>
b. docker kill <container>
c. docker halt <container>
d. docker pause <container>
```
<details>
<summary>Solution</summary>

**`a. docker stop <container>`**

</details>


:question: [CLI] 8. How to start a stopped container?

```
a. docker start <container>
b. docker run <container>
c. docker resume <container>
d. docker begin <container>
```
<details>
<summary>Solution</summary>

**`a. docker start <container>`**

</details>


:question: [CLI] 9. Which command shows container logs?

```
a. docker logs <container>
b. docker log <container>
c. docker show logs <container>
d. docker display logs <container>
```
<details>
<summary>Solution</summary>

**`a. docker logs <container>`**

</details>


:question: [CLI] 10. Which command executes a command in a running container?

```
a. docker exec -it <container> <command>
b. docker run -it <container> <command>
c. docker start -it <container> <command>
d. docker enter <container> <command>
```
<details>
<summary>Solution</summary>

**`a. docker exec -it <container> <command>`**

</details>


:question: [CLI] 11. Which command shows the status of containers?

```
a. docker ps
b. docker status
c. docker info
d. docker inspect
```
<details>
<summary>Solution</summary>

**`a. docker ps`**

</details>


:question: [CLI] 12. Which command removes an image?

```
a. docker rm
b. docker rmi
c. docker delete
d. docker remove image
```
<details>
<summary>Solution</summary>

**`b. docker rmi`**

</details>


:question: [CLI] 13. Which command builds an image from a Dockerfile?

```
a. docker build
b. docker create
c. docker make
d. docker compile
```
<details>
<summary>Solution</summary>

**`a. docker build`**

</details>


:question: [CLI] 14. Which command shows docker system information?

```
a. docker stats
b. docker info
c. docker system
d. docker version
```
<details>
<summary>Solution</summary>

**`b. docker info`**

</details>


:question: [CLI] 15. Which command shows docker version?

```
a. docker --version
b. docker version
c. docker info --version
d. docker stats --version
```
<details>
<summary>Solution</summary>

**`b. docker version`**

</details>


:question: [CLI] 16. Which command prunes unused docker objects?

```
a. docker clean
b. docker prune
c. docker remove unused
d. docker delete
```
<details>
<summary>Solution</summary>

**`b. docker prune`**

</details>


:question: [CLI] 17. Which command shows container resource usage?

```
a. docker stats
b. docker info
c. docker inspect
d. docker logs
```
<details>
<summary>Solution</summary>

**`a. docker stats`**

</details>


:question: [CLI] 18. Which command commits a container to an image?

```
a. docker commit
b. docker save
c. docker export
d. docker build
```
<details>
<summary>Solution</summary>

**`a. docker commit`**

</details>


:question: [CLI] 19. Which command saves an image to a tar file?

```
a. docker save
b. docker export
c. docker commit
d. docker backup
```
<details>
<summary>Solution</summary>

**`a. docker save`**

</details>


:question: [CLI] 20. Which command loads an image from a tar file?

```
a. docker load
b. docker import
c. docker restore
d. docker upload
```
<details>
<summary>Solution</summary>

**`a. docker load`**

</details>


## Dockerfile

:question: [Dockerfile] 21. Which Dockerfile instruction sets the base image?

```
a. BASE
b. FROM
c. IMAGE
d. START
```
<details>
<summary>Solution</summary>

**`b. FROM`**

</details>


:question: [Dockerfile] 22. Which instruction runs a command during build?

```
a. EXEC
b. RUN
c. CMD
d. DO
```
<details>
<summary>Solution</summary>

**`b. RUN`**

</details>


:question: [Dockerfile] 23. Which instruction copies files from host to image?

```
a. MOVE
b. COPY
c. TRANSFER
d. PUT
```
<details>
<summary>Solution</summary>

**`b. COPY`**

</details>


:question: [Dockerfile] 24. What is the difference between COPY and ADD?

```
a. No difference
b. ADD can extract archives and download URLs
c. COPY can extract archives
d. ADD is deprecated
```
<details>
<summary>Solution</summary>

**`b. ADD can extract archives and download URLs`**

</details>


:question: [Dockerfile] 25. Which instruction sets the working directory?

```
a. CD
b. WORKDIR
c. DIR
d. PATH
```
<details>
<summary>Solution</summary>

**`b. WORKDIR`**

</details>


:question: [Dockerfile] 26. Which instruction exposes a port?

```
a. OPEN
b. EXPOSE
c. PORT
d. LISTEN
```
<details>
<summary>Solution</summary>

**`b. EXPOSE`**

</details>


:question: [Dockerfile] 27. Which instruction sets environment variables?

```
a. SET
b. ENV
c. VAR
d. CONFIG
```
<details>
<summary>Solution</summary>

**`b. ENV`**

</details>


:question: [Dockerfile] 28. Which instruction defines the default command?

```
a. RUN
b. CMD
c. EXEC
d. START
```
<details>
<summary>Solution</summary>

**`b. CMD`**

</details>


:question: [Dockerfile] 29. Which instruction defines the entry point?

```
a. CMD
b. ENTRYPOINT
c. EXEC
d. RUN
```
<details>
<summary>Solution</summary>

**`b. ENTRYPOINT`**

</details>


:question: [Dockerfile] 30. Which instruction adds metadata?

```
a. LABEL
b. META
c. INFO
d. TAG
```
<details>
<summary>Solution</summary>

**`a. LABEL`**

</details>


:question: [Dockerfile] 31. Which instruction creates a volume?

```
a. VOLUME
b. MOUNT
c. BIND
d. SHARE
```
<details>
<summary>Solution</summary>

**`a. VOLUME`**

</details>


:question: [Dockerfile] 32. Which instruction sets user?

```
a. USER
b. SETUSER
c. AS
d. SU
```
<details>
<summary>Solution</summary>

**`a. USER`**

</details>


:question: [Dockerfile] 33. Which instruction is used for health checks?

```
a. HEALTH
b. HEALTHCHECK
c. CHECK
d. STATUS
```
<details>
<summary>Solution</summary>

**`b. HEALTHCHECK`**

</details>


:question: [Dockerfile] 34. Which instruction skips cache for the next instruction?

```
a. NOCACHE
b. SKIP
c. FORCE
d. --no-cache is a build flag
```
<details>
<summary>Solution</summary>

**`d. --no-cache is a build flag`**

</details>


:question: [Dockerfile] 35. What does the .dockerignore file do?

```
a. Ignores files in build context
b. Ignores files in image
c. Ignores files in container
d. Ignores files in registry
```
<details>
<summary>Solution</summary>

**`a. Ignores files in build context`**

</details>


:question: [Dockerfile] 36. Which instruction can be used multiple times without adding layers?

```
a. RUN
b. COPY
c. ENV
d. FROM
```
<details>
<summary>Solution</summary>

**`c. ENV`**

</details>


:question: [Dockerfile] 37. Which instruction adds files and can download URLs?

```
a. COPY
b. ADD
c. GET
d. DOWNLOAD
```
<details>
<summary>Solution</summary>

**`b. ADD`**

</details>


:question: [Dockerfile] 38. Which instruction sets the shell?

```
a. SHELL
b. SH
c. BASH
d. CMD
```
<details>
<summary>Solution</summary>

**`a. SHELL`**

</details>


:question: [Dockerfile] 39. Which instruction stops the build at that point?

```
a. STOP
b. END
c. BREAK
d. Dockerfile ends with last instruction
```
<details>
<summary>Solution</summary>

**`d. Dockerfile ends with last instruction`**

</details>


:question: [Dockerfile] 40. What is a multi-stage build?

```
a. Building multiple images
b. Using multiple FROM instructions
c. Building in stages
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


## Docker Compose

:question: [Compose] 41. What is Docker Compose?

```
a. A tool to define and run multi-container Docker applications
b. A tool to build images
c. A tool to manage networks
d. A tool to manage volumes
```
<details>
<summary>Solution</summary>

**`a. A tool to define and run multi-container Docker applications`**

</details>


:question: [Compose] 42. What file does Docker Compose use?

```
a. docker-compose.yml
b. compose.yaml
c. Both a and b
d. docker.yml
```
<details>
<summary>Solution</summary>

**`c. Both a and b`**

</details>


:question: [Compose] 43. Which command starts services defined in compose file?

```
a. docker-compose up
b. docker compose up
c. Both a and b
d. docker run compose
```
<details>
<summary>Solution</summary>

**`c. Both a and b`**

</details>


:question: [Compose] 44. Which command stops services?

```
a. docker-compose down
b. docker compose down
c. Both
d. docker stop compose
```
<details>
<summary>Solution</summary>

**`c. Both`**

</details>


:question: [Compose] 45. Which key defines services in compose file?

```
a. services
b. containers
c. apps
d. images
```
<details>
<summary>Solution</summary>

**`a. services`**

</details>


:question: [Compose] 46. Which key defines volumes in compose?

```
a. volumes
b. mounts
c. binds
d. storage
```
<details>
<summary>Solution</summary>

**`a. volumes`**

</details>


:question: [Compose] 47. Which key defines networks in compose?

```
a. networks
b. net
c. connections
d. links
```
<details>
<summary>Solution</summary>

**`a. networks`**

</details>


:question: [Compose] 48. What does 'depends_on' do?

```
a. Defines dependencies between services
b. Defines order of startup
c. Both a and b
d. Defines ports
```
<details>
<summary>Solution</summary>

**`c. Both a and b`**

</details>


:question: [Compose] 49. What is the default network driver in compose?

```
a. bridge
b. host
c. overlay
d. none
```
<details>
<summary>Solution</summary>

**`a. bridge`**

</details>


:question: [Compose] 50. Which command builds images in compose?

```
a. docker-compose build
b. docker compose build
c. Both
d. docker build compose
```
<details>
<summary>Solution</summary>

**`c. Both`**

</details>


:question: [Compose] 51. Which command shows logs in compose?

```
a. docker-compose logs
b. docker compose logs
c. Both
d. docker logs compose
```
<details>
<summary>Solution</summary>

**`c. Both`**

</details>


:question: [Compose] 52. What does 'restart' policy do?

```
a. Restarts containers on failure
b. Restarts services
c. Both
d. Stops containers
```
<details>
<summary>Solution</summary>

**`c. Both`**

</details>


:question: [Compose] 53. Which key sets environment variables?

```
a. env
b. environment
c. vars
d. config
```
<details>
<summary>Solution</summary>

**`b. environment`**

</details>


:question: [Compose] 54. Which key maps ports?

```
a. ports
b. expose
c. publish
d. map
```
<details>
<summary>Solution</summary>

**`a. ports`**

</details>


:question: [Compose] 55. What is the difference between ports and expose?

```
a. ports publish to host, expose only documents
b. expose publishes, ports documents
c. No difference
d. ports for internal, expose for external
```
<details>
<summary>Solution</summary>

**`a. ports publish to host, expose only documents`**

</details>


## Docker Volumes

:question: [Volumes] 56. What is a Docker volume?

```
a. A way to persist data
b. A way to share data between containers
c. Managed by Docker
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Volumes] 57. Which command creates a volume?

```
a. docker volume create
b. docker create volume
c. docker volume add
d. docker add volume
```
<details>
<summary>Solution</summary>

**`a. docker volume create`**

</details>


:question: [Volumes] 58. Which command lists volumes?

```
a. docker volume ls
b. docker volumes
c. docker volume list
d. docker list volumes
```
<details>
<summary>Solution</summary>

**`a. docker volume ls`**

</details>


:question: [Volumes] 59. Which command removes a volume?

```
a. docker volume rm
b. docker volume delete
c. docker rm volume
d. docker delete volume
```
<details>
<summary>Solution</summary>

**`a. docker volume rm`**

</details>


:question: [Volumes] 60. What is a bind mount?

```
a. Mounting a host directory
b. Mounting a volume
c. Mounting a file
d. Mounting a network
```
<details>
<summary>Solution</summary>

**`a. Mounting a host directory`**

</details>


:question: [Volumes] 61. What is the difference between volume and bind mount?

```
a. Volume is managed by Docker, bind mount is host path
b. Bind mount is managed by Docker
c. No difference
d. Volume is for files, bind for directories
```
<details>
<summary>Solution</summary>

**`a. Volume is managed by Docker, bind mount is host path`**

</details>


:question: [Volumes] 62. Which flag uses a volume in docker run?

```
a. -v
b. --volume
c. Both
d. --mount
```
<details>
<summary>Solution</summary>

**`c. Both`**

</details>


:question: [Volumes] 63. Which flag uses a bind mount?

```
a. -v
b. --bind
c. --mount
d. All of the above
```
<details>
<summary>Solution</summary>

**`a. -v`**

</details>


:question: [Volumes] 64. Can volumes be shared between containers?

```
a. Yes
b. No
c. Only same host
d. Only different hosts
```
<details>
<summary>Solution</summary>

**`a. Yes`**

</details>


:question: [Volumes] 65. What happens to volume data when container is removed?

```
a. Data is lost
b. Data persists
c. Data is copied
d. Data is moved
```
<details>
<summary>Solution</summary>

**`b. Data persists`**

</details>


## Docker Networking

:question: [Networking] 66. What is the default network in Docker?

```
a. bridge
b. host
c. none
d. overlay
```
<details>
<summary>Solution</summary>

**`a. bridge`**

</details>


:question: [Networking] 67. Which command lists networks?

```
a. docker network ls
b. docker networks
c. docker network list
d. docker list networks
```
<details>
<summary>Solution</summary>

**`a. docker network ls`**

</details>


:question: [Networking] 68. Which command creates a network?

```
a. docker network create
b. docker create network
c. docker network add
d. docker add network
```
<details>
<summary>Solution</summary>

**`a. docker network create`**

</details>


:question: [Networking] 69. Which command connects a container to a network?

```
a. docker network connect
b. docker connect network
c. docker network attach
d. docker attach network
```
<details>
<summary>Solution</summary>

**`a. docker network connect`**

</details>


:question: [Networking] 70. Which command disconnects a container from a network?

```
a. docker network disconnect
b. docker disconnect network
c. docker network detach
d. docker detach network
```
<details>
<summary>Solution</summary>

**`a. docker network disconnect`**

</details>


:question: [Networking] 71. What is bridge network?

```
a. Default network for containers
b. Allows communication between containers
c. Isolated network
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Networking] 72. What is host network?

```
a. Uses host's network stack
b. Containers share host IP
c. No isolation
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Networking] 73. What is none network?

```
a. No network access
b. Isolated
c. Only loopback
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Networking] 74. What is overlay network?

```
a. For swarm mode
b. Multi-host networking
c. For Kubernetes
d. All of the above
```
<details>
<summary>Solution</summary>

**`a. For swarm mode`**

</details>


:question: [Networking] 75. Which driver is used for overlay?

```
a. overlay
b. bridge
c. host
d. none
```
<details>
<summary>Solution</summary>

**`a. overlay`**

</details>


## Docker Images

:question: [Images] 76. Which command pulls an image?

```
a. docker pull
b. docker get
c. docker download
d. docker fetch
```
<details>
<summary>Solution</summary>

**`a. docker pull`**

</details>


:question: [Images] 77. Which command pushes an image?

```
a. docker push
b. docker upload
c. docker send
d. docker publish
```
<details>
<summary>Solution</summary>

**`a. docker push`**

</details>


:question: [Images] 78. Which command tags an image?

```
a. docker tag
b. docker label
c. docker name
d. docker rename
```
<details>
<summary>Solution</summary>

**`a. docker tag`**

</details>


:question: [Images] 79. What is a dangling image?

```
a. Image not tagged
b. Image with no repository
c. Orphaned image
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Images] 80. Which command removes dangling images?

```
a. docker image prune
b. docker prune images
c. docker rmi dangling
d. docker clean images
```
<details>
<summary>Solution</summary>

**`a. docker image prune`**

</details>


:question: [Images] 81. What is the difference between save and export?

```
a. save saves image, export saves container
b. export saves image, save saves container
c. No difference
d. save includes layers, export flattens
```
<details>
<summary>Solution</summary>

**`a. save saves image, export saves container`**

</details>


:question: [Images] 82. Which command shows image history?

```
a. docker history
b. docker image history
c. docker inspect history
d. docker logs history
```
<details>
<summary>Solution</summary>

**`a. docker history`**

</details>


:question: [Images] 83. What is a base image?

```
a. The first FROM in Dockerfile
b. The smallest image
c. The official image
d. The latest image
```
<details>
<summary>Solution</summary>

**`a. The first FROM in Dockerfile`**

</details>


:question: [Images] 84. What is a parent image?

```
a. The image from which another is built
b. The image that builds another
c. The base image
d. All of the above
```
<details>
<summary>Solution</summary>

**`a. The image from which another is built`**

</details>


:question: [Images] 85. Which command shows image layers?

```
a. docker inspect
b. docker history
c. docker layers
d. docker image layers
```
<details>
<summary>Solution</summary>

**`b. docker history`**

</details>


## Docker Containers

:question: [Containers] 86. What are the states of a container?

```
a. Created, Running, Paused, Stopped
b. Started, Running, Exited
c. Created, Running, Restarting, Exited
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Containers] 87. Which command pauses a container?

```
a. docker pause
b. docker stop
c. docker halt
d. docker suspend
```
<details>
<summary>Solution</summary>

**`a. docker pause`**

</details>


:question: [Containers] 88. Which command unpauses a container?

```
a. docker unpause
b. docker resume
c. docker start
d. docker continue
```
<details>
<summary>Solution</summary>

**`a. docker unpause`**

</details>


:question: [Containers] 89. Which command kills a container?

```
a. docker kill
b. docker stop
c. docker terminate
d. docker end
```
<details>
<summary>Solution</summary>

**`a. docker kill`**

</details>


:question: [Containers] 90. What is the difference between stop and kill?

```
a. stop sends SIGTERM, kill sends SIGKILL
b. kill sends SIGTERM, stop sends SIGKILL
c. No difference
d. stop is graceful, kill is immediate
```
<details>
<summary>Solution</summary>

**`a. stop sends SIGTERM, kill sends SIGKILL`**

</details>


:question: [Containers] 91. Which command shows container processes?

```
a. docker top
b. docker ps
c. docker processes
d. docker list
```
<details>
<summary>Solution</summary>

**`a. docker top`**

</details>


:question: [Containers] 92. Which command copies files to/from container?

```
a. docker cp
b. docker copy
c. docker transfer
d. docker move
```
<details>
<summary>Solution</summary>

**`a. docker cp`**

</details>


:question: [Containers] 93. Which command shows container changes?

```
a. docker diff
b. docker changes
c. docker inspect diff
d. docker log diff
```
<details>
<summary>Solution</summary>

**`a. docker diff`**

</details>


:question: [Containers] 94. What is a container?

```
a. Running instance of an image
b. A stopped image
c. A file system
d. A process
```
<details>
<summary>Solution</summary>

**`a. Running instance of an image`**

</details>


:question: [Containers] 95. Can a container be restarted?

```
a. Yes, with docker restart
b. No
c. Only if stopped
d. Only if running
```
<details>
<summary>Solution</summary>

**`a. Yes, with docker restart`**

</details>


## Docker Registry

:question: [Registry] 96. What is Docker Hub?

```
a. Official registry
b. Public registry
c. Default registry
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Registry] 97. Which command logs in to registry?

```
a. docker login
b. docker auth
c. docker connect
d. docker access
```
<details>
<summary>Solution</summary>

**`a. docker login`**

</details>


:question: [Registry] 98. Which command logs out?

```
a. docker logout
b. docker exit
c. docker disconnect
d. docker unauth
```
<details>
<summary>Solution</summary>

**`a. docker logout`**

</details>


:question: [Registry] 99. What is a private registry?

```
a. Registry not public
b. Local registry
c. Secured registry
d. All of the above
```
<details>
<summary>Solution</summary>

**`d. All of the above`**

</details>


:question: [Registry] 100. Which command searches registry?

```
a. docker search
b. docker find
c. docker query
d. docker lookup
```
<details>
<summary>Solution</summary>

**`a. docker search`**

</details>

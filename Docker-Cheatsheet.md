# Docker Cheatsheet
## What's Docker?

Docker is an environment virtualization tool that takes advantage of kernel-based virtualization, as opposed to hardware-based virtualization. This reduces the performance impact on the host machine. 

## Definitions
Docker, Docker Compose, Docker Toolbox, Images, Containers. What do all these words mean?

  * Image: All of the hardware files that are needed by a single application to run, including system libraries.
    This is built according to the commands specified in a file called a `Dockerfile`. 

  * Container: A single running instance of an image. This is what actually executes code.

  * Docker (or Docker Engine): This is the main hypervisor that manages resources required to actually execute
    the container's application. This is the thing responsible for building the images (more on that later), 
    mapping ports, and execution of any programs.

  * Docker Toolbox: Windows and Mac application that runs Docker within a Virtualbox Environment. 
    Docker Engine and Docker Compose come pre-installed with this.

  * Docker Compose: This is a thin layer that runs on top of Docker that helps tie together related
    containers into a service.

    For example, if you have an application that depends on a database, then you will need 2 containers:
    one to run the database, and another to run the application. However, only using the Docker engine will
    result in a clumsy hosting ecosystem which will be near impossible to maintain or even reason about.

    This is where Docker compose comes in. Docker compose reads a configuration file (`docker-compose.yaml`)
    that reads in everything a service needs to run, how it should be networked, the order in which the 
    containers will be started, etc. Docker Compose handles all of the unimportant minutiae.

## Common Linux/MacOS commands for Docker
### Docker Engine

* How do I see all running containers on my computer?
  * `$ docker ps`
* How do I stop a container?
  * `$ docker stop <CONTAINER NAME>`
* How do I remove a container?
  * `$ docker rm <CONTAINER NAME>` (Container must first be stopped before removing)
* How do I see all containers on my computer, even stopped ones?
  * `$ docker ps -a`
* How do I remove all containers on my computer?
  * All containers must be deleted from a stopped/terminated state
  * `$ docker stop $(docker ps -aq)`
  * `$ docker rm $(docker ps -aq)`
* How do I see the logs coming from a container?
  * `$ docker logs <CONTAINER NAME>`
* How do I see all images on my computer?
  * `$ docker images -a`
* How do I remove all images on my computer?
  * No images can be deleted when a container is still using it
  * `$ docker volume rm $(docker volume ls -q)`
* How do I see all volumes on my computer?
  * `$ docker volume ls`
* How do I delete all volumes on my computer?
  * All containers using a volume have to be removed before deleting a volume.
  * `$ docker volume rm $(dokcer volume ls -q)`
----
### Docker Compose

* I want to start a docker-compose service.
  * Traverse to the directory holding the docker-compose file, and run `$ docker-compose up`
* I don't like how docker-compose hijacks my terminal when I run a service. Any way to fix that?
  * Traverse to the directory holding the docker-compose file, and run `$ docker-compose up -d`
* I want to stop a docker-compose service.
  * Traverse to the directory holding the docker-compose file, and run `$ docker-compose down`
* I want to see all logs associated with a docker-compose service.
  * Traverse to the directory holding the docker-compose file, and run `$ docker-compose logs`
* I want to build all custom images for my docker-compose service.
  * Traverse to the directory holding the docker-compose file, and run `$ docker-compose build`
* I want to build all custom images for my docker-compose service, and then run my service in one command.
  * Traverse to the directory holding the docker-compose file, and run `$ docker-compose up --build`
# Brief
Explain about cliboa local development envieonment.

# Requirements
Install git, docker, docker-composer or etc...
* https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
* https://docs.docker.com/get-docker/
* https://docs.docker.com/compose/install/


# Build Local Environment

```
# Firstly, clone cliboa repository on your local
git clone https://github.com/BrainPad/cliboa.git

# Build docker image
cd cliboa/docker
docker-compose build

# Run docker container
docker-compose up -d

# check docker container
docker ps 
CONTAINER ID        IMAGE                      COMMAND             CREATED             STATUS              PORTS               NAMES
4e288fb3bf40        docker_cliboa_debian_dev   "bash"              45 hours ago        Up 17 hours                             cliboa_debian_dev

# login docker container and clone cliboa again
docker exec -it cliboa_debian_dev bash
root@4e288fb3bf40:/#

cd /usr/local/
git clone https://github.com/BrainPad/cliboa.git

# develop under cliboa dir
```





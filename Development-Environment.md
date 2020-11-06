# Brief
Explain about cliboa local development envieonment.

# Requirements
Install git, docker, docker-compose, python, pipenv or etc...
* https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
* https://docs.docker.com/get-docker/
* https://docs.docker.com/compose/install/
* https://docs.python-guide.org
* https://pipenv.pypa.io/en/latest/install/#installing-pipenv


# Build Local Environment

```
# Firstly, clone cliboa repository on your local computer
cd /usr/local
git clone https://github.com/BrainPad/cliboa.git

# It is possible to develop under cliboa dir on your local computer. Bind in Dockerfile synchronizes src code to that on docker container. 
cd cliboa

# Build docker image
cd tools/docker
docker-compose build

# Run docker container
docker-compose up -d

# check docker container
docker ps 
CONTAINER ID        IMAGE                      COMMAND             CREATED             STATUS              PORTS               NAMES
4e288fb3bf40        docker_cliboa_debian_dev   "bash"              45 hours ago        Up 17 hours                             cliboa_debian_dev

# login docker container
docker exec -it cliboa_debian_dev bash
root@4e288fb3bf40:/#

# It is possible to develop under cliboa dir on docker container
cd /usr/local/cliboa

# install dependencies
pipenv install Pipfile
```


# initialize development environment
```
cd /usr/local/cliboa
python3 tools/script/init_dev.py

# install dependencies
pipenv install --dev
```


# unit test
```
cd /usr/local/cliboa

# execute
pipenv run coverage
```

# format
```
cd /usr/local/cliboa

# execute
pipenv run lintfix
```

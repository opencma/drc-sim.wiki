# Before Installing
- This guide will assume Docker is already installed.
- The [[install script]] is a better alternative for supported operating systems.
- A Linux host is still required. Windows and OS X docker hosts will not work.

# Installing the Image

The [Docker hub](https://hub.docker.com/r/rolandoislas/drc-sim/) option:

`docker pull rolandoislas/drc-sim`

Alternatively, an image can be created directly from the repo.

`docker build --tag=drc-sim /path/to/repo`

# Running Docker

Create a volume for persistent storage.

`docker volume create --name drc`

The Docker image has the same syntax as running from the [[CLI normally|Connecting#running--cli]].

`docker run -p=50000-50002 --net=host --privileged -v=drc:/root/.drc-sim rolandoislas/drc-sim <command>`

Interfaces can be listed with ifconfig:

`docker run --net=host --privileged --entrypoint /sbin/ifconfig rolandoislas/drc-sim -a`
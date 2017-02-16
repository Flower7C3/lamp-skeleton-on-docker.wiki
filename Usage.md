## 1. Prepare containers

1. Clone this repo to *~/www/* directory.
2. Write custom configuration in *./docker/_config.local.sh* file.
3. Build *docker-compose.yml* file with `./configure.sh` script (on Windows with GIT bash).
4. Enjoy *docker-compose* in *./* directory.


## 2. Configure domains with symlink

> This option works only on Unix (Linux/OS X)

1. Create or edit *./domains/_hosts.list* file. See *./domains/_hosts.list.dist* file for example or *./bin/create-domains.sh* script.
2. Run *create-domains.sh* script on *proxy* container: `docker exec -t proxy sh -c "exec /var/www/bin/create-domains.sh"`


## 3. Configure domains without symlink

Just create proper domain directory in *./domains/* directory. See below the domains in **[WWW containers](#www-containers)** section.


## 4. Connection

* Some containers has exposed ports to localhost. See below in **[Config review](#2-config-review)** section for more info.
* In applications instead docker container IP use container name as host address.
* You can connect to container command line with docker: `docker exec -ti $CONTAINER_NAME bash`
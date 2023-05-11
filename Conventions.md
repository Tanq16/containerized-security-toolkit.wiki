The images are mainly meant to be used as a linux system for work. The idea is to have a container with a mount of a persistent storage directory that stays intact even across container spin down and spin up cycles. The shell history or any required configuration file can be shared with the docker for persistence as well. The structure of the `docker_work` directory is something like the follows &rarr;

```
$ tree docker_work -a -L 1
docker_work
├── persist
├── run.sh
└── .zsh_history
```

The optional `run.sh` script can be customized to contain any custom script instructions needed to get a container ready for work. This can be directly run from the home directory as it's copied automatically in the start image function described in the previous section. The `.zsh_history` files are also automatically copied in and out within the start and stop functions.

The images are built with the intention of SSH-ing into it and making use of `tmux` to work. While they can be exec-ed into as well, using SSH has the following advantages &rarr;

* the container can be deployed on separate machines (like cloud VMs) and then SSH-ed into via non-standard ports
* using SSH allows dynamic port forwarding allowing easy access to web-based services within the container through browsers with the appropriate proxy setup
* it fixes certain visual discrepancies that appear when exec-ing into the image

The password is randomly generated and stored in the `current_docker_password` file in the current directory as well as printed out when the container is built and run.

The `start_work` function also includes a `$@`, mainly to add other port publish arguments or volume mounts arguments if necessary. Example &rarr; if a Golang based directory structure is to be shared, then use the argument of `-v /path/to/host/go_programs/:/root/go/src` with the `start_work` command.

The general conventions followed for building/running the images are &rarr;

* port mapping follows convention &rarr; `shared port` = `port + 50000`
* port for dynamic port forwarding when SSH-ing into the container = `65500`
* volume mount to `/persist` (helps with persistence across runs or sessions)
* general tool installations should be under `/opt` while executables under `/opt/executables` (has already been added to path within the dockerfiles)
* optionally maintain a `run.sh` file for common stuff to run when the container starts (also helps with persistence of custom script instructions)

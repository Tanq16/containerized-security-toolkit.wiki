Use the following command to make the necessary directory structure &rarr;

```bash
mkdir -p $HOME/docker_work/persist
```

With this in place, the following functions should be added to the host profile or the respective shell rc file &rarr;

### Start Image Function

```bash
start_work(){
    # run the container
    docker run --name="sec_docker" --rm -d \
    -v $HOME/docker_work/persist/:/persist -p 50022:22 $@ -it tanq16/sec_docker:main \
    zsh -c "service ssh start; tail -f /dev/null"
    # copy back prior history if it exists
    if [ -f $HOME/docker_work/.zsh_history ]
        then docker cp $HOME/docker_work/.zsh_history sec_docker:/root/.zsh_history
    fi
    # copy the run.sh file to act as kind of a bootstrap script
    docker cp $HOME/docker_work/run.sh sec_docker:/root/run.sh
    # create a new password for SSH-ing into the docker image
    new_pass=$(cat /dev/random | head -c 20 | base64 | tr -d '=+/')
    # print the new password and store in a file in the current directory
    echo "Password: $new_pass"
    echo $new_pass > current_docker_password
    # set the new password
    docker exec -e newpp="$new_pass" sec_docker zsh -c 'echo "root:$(printenv newpp)" | chpasswd'
}
```

### Stop Image Function

```bash
stop_work(){
    # copy (save) the command history
    docker cp sec_docker:/root/.zsh_history $HOME/docker_work/.zsh_history
    docker stop sec_docker -t 0
}
```

Similar functions without the SSH requirements (instead only using `docker exec`) can be done with the following functions &rarr;

### Functions for Start, Stop and Shell into the Container

```bash
shell_work(){
    docker exec -it sec_docker_direct zsh
}
begin_work(){
    docker run --name="sec_docker_direct" --rm -v $HOME/docker_work/persist/:/persist -d -it tanq16/sec_docker:main
    # copy back prior history if it exists
    if [ -f $HOME/docker_work/.zsh_history ]
        then docker cp $HOME/docker_work/.zsh_history sec_docker_direct:/root/.zsh_history
    fi
    # copy the run.sh file to act as kind of a bootstrap script
    docker cp $HOME/docker_work/run.sh sec_docker_direct:/root/run.sh

}
end_work(){
    # copy (save) the command history
    docker cp sec_docker_direct:/root/.zsh_history $HOME/docker_work/.zsh_history
    docker stop sec_docker_direct -t 0
}
```

The workflow can be used as follows:

```bash
start_work # prints the password to SSH into the container

ssh root@localhost -p 50022 -D 65500 # ssh into the container with dynamic port forwarding

stop_work # stop the container
```

Now, the start function can be executed with the `start_work` command to start the container in a detached state which can be SSH-ed into using the password that is printed on the screen after the container ID. 

*Note:* Start `vim` to trigger auto plugin install, which takes ~5-10 seconds, then exit so that `vim` is fully configured for the entirety the same session.

Calling `stop_work` after exiting the container will stop the running container and store the history on the host to copy it back when the image is launched the next time.

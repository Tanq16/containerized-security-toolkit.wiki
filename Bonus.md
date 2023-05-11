To run any python based tools from the container, usually an appropriately named python venv directory will be already placed in the tool directory. Activate that and install requirements to use the tool. This is kind of a forced habit to always use venvs so that the base python library structure doesn't get messed up. Although, even if it does, the image can be restarted from fresh pretty quickly without any real loss of data.

To ssh into the docker without adding it to the hosts file, use the following command &rarr;

```bash
ssh -o "StrictHostKeyChecking=no" -o "UserKnownHostsFile=/dev/null" root@localhost -p 50232
```

or add the following alias to the rc file for your default shell &rarr;

```bash
alias sshide='ssh -o "StrictHostKeyChecking=no" -o "UserKnownHostsFile=/dev/null"'
```
    
This is automatically installed when setting up CLI-Productivity Suite on the host machine.

To remove dangling images when refreshing with new builds, use the `docker rm` command or the following alias from the CLI-Productivity Suite &rarr;

```bash
alias dockernonerm='for i in $(docker images -f dangling=true -q); do docker image rm $i; done'
```

It is also useful to have buildkit enabled when building the images locally. This can be done by using the following command or adding it to the shell rc file &rarr;

```bash
export DOCKER_BUILDKIT=1
```

Docker buildkit can be disabled by making the above 0.

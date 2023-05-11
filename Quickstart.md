# Quickstart

For a better setup, check out the [Example Workflow](#example-workflow) section. For a quick and dirty run, copy and paste the following commands in order to get into a working image &rarr;

```bash
mkdir -p $HOME/docker_work/persist
```

```bash
docker run --name="security_docker" \
-v $HOME/docker_work/persist/:/persist \
-p 50022:22 --rm -d -it tanq16/sec_docker:main \
zsh -c "service ssh start; tail -f /dev/null"
```

```bash
docker exec -e newpp="docker" security_docker zsh -c 'echo "root:$(printenv newpp)" | chpasswd'
```

```bash
ssh root@localhost -p 50022
```

Finally, stop the container with the following &rarr;

```bash
docker stop security_docker -t 0
```

*Note:* Use `tanq16/sec_docker:main_apple` for the ARM variant. Change the password if needed, otherwise there is a better method for it in the [Example Workflow](#example-workflow) section. We'll also revisit SSH vs. exec-ing into the container in the same section.

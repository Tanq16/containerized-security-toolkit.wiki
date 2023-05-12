For a comprehensive and repeatable setup, check out the [Example Workflow](https://github.com/Tanq16/containerized-security-toolkit/wiki/Example-Workflow) section of the wiki. This section shows a quick run.

First, create a directory for persistence so that it can be mounted for every container execution &rarr;

```bash
mkdir -p $HOME/docker_work/persist
```

Next, run the image (Docker will pull it automatically) with a command to start the SSH server and read `/dev/null` to keep the image alive &rarr;

```bash
docker run --name="security_docker" \
-v $HOME/docker_work/persist/:/persist \
-p 50022:22 --rm -d -it tanq16/sec_docker:main \
zsh -c "service ssh start; tail -f /dev/null"
```

Then, use `docker exec` to set a password for the root user. The following command sets it as `docker`, but this should be replaced as necessary &rarr;

```bash
docker exec -e newpp="docker" security_docker zsh -c 'echo "root:$(printenv newpp)" | chpasswd'
```

With all that done, the image can be SSH-ed into, as if it were a linux machine. Data that needs to be persisted should live in `/persist/`, which is present on the host at `$HOME/docker_work/persist/`.

```bash
ssh root@localhost -p 50022
```

Finally, stop the container with the following &rarr;

```bash
docker stop security_docker -t 0
```

*Note:* Use the other tags for the other variants of images. The password should be changed if needed, otherwise, there is a better method for it in the [Example Workflow](https://github.com/Tanq16/containerized-security-toolkit/wiki/Example-Workflow) section. There are also other details about SSH vs. exec-ing into the container in the other sections.

---

***Read Next &rarr; [Example Workflow](https://github.com/Tanq16/containerized-security-toolkit/wiki/Example-Workflow)***

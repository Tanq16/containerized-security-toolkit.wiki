To pull a pre-built image, use the following &rarr;

```bash
docker pull tanq16/sec_docker:<tag>
```

Here, the `<tag>` can be one of the following &rarr;

* `main` &rarr; x86-64 image security image
* `main_apple` &rarr; ARM image security image
* `minimal` &rarr; x86-64 image minimal security image
* `minimal_apple` &rarr; ARM image minimal security image

The security image builds are pretty large in size due to some of the tools like `msfconsole` and `az-cli`. So the images are around 7 GB in size. The minimal security image builds are relatively much smaller around 2GB in size.

The containers can be built by cloning and using `docker build` command.

### Example build command

To build, use the following &rarr;

```bash
git clone https://github.com/tanq16/dockers
cd dockers/security_docker
docker build -t <your_tag> .
```

The directory also contains a Dockerfile for ARM images, which can be specified using the `--file Dockerfile.AppleSilicon` flag for the `docker build` command.

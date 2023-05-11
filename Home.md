This repository contains Dockerfiles for ARM (Apple Silicon) and x86_64 variants of a security focussed docker image. The main resources here are as follows &rarr;

* An image that contains many security focussed tools
* The minimal folder contains a security image with most tools and a lower image size

The images are built via GitHub Actions and pushed to Docker Hub for both x86-64 and ARM ((built using [Buildx](https://docs.docker.com/buildx/working-with-buildx/))) architectures.

The image is called `sec_docker` and it has the [cli-productivity-suite](https://github.com/tanq16/cli-productivity-suite) preinstalled within the image. Executables are built and copied over from another image which is built once a month at the [tool_builder](https://github.com/tanq16/dockers_tool_builder).


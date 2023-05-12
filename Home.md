This project contains several Dockerfiles for ARM (Apple Silicon) and x86_64 variants of security focussed docker images. The main resources here are as follows &rarr;

- **Security Image** &rarr; An image that contains many security focussed tools
- **Minimal Security Image** &rarr; The minimal folder contains a security image with most tools and a lower image size
- **Threat Hunt Image** &rarr; An image that contains tools and for threat hunting

The images are built via GitHub Actions and pushed to Docker Hub for both x86-64 and ARM (built using [Buildx](https://docs.docker.com/buildx/working-with-buildx/)) architectures.

The image is called `sec_docker` and multiple versions of it are uploaded as different tags, such as &rarr;

| | x86\_64 Image | ARM Image |
| --- | --- | --- |
| Security | `main` | `main_apple` |
| Security Minimal | `minimal` | `minimal_apple` |
| Threat Hunt | `thmain` | `thmain_apple` |

It has the [cli-productivity-suite](https://github.com/tanq16/cli-productivity-suite) preinstalled within the image. Executables, primarily Go-lang executables, are built and copied over from another image which is built once a month at the [tool_builder](https://github.com/tanq16/dockers_tool_builder).

The rest of the wiki goes over using the pre-built images, building it with modifications, conventions considered when creating the Dockerfiles, and different ways it can be used.

I recommend starting at [Quickstart](https://github.com/Tanq16/containerized-security-toolkit/wiki/1.-Quickstart), which essentially holds the same information as the project readme. After that, take a look at an [Example Workflow](https://github.com/Tanq16/containerized-security-toolkit/wiki/2.-Example-Workflow). To get a list of tools that are available in the docker image, refer to [Tools List](https://github.com/Tanq16/containerized-security-toolkit/wiki/Tools-List).

---

***Read Next &rarr; [Quickstart](https://github.com/Tanq16/containerized-security-toolkit/wiki/1.-Quickstart)***
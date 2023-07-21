## Overview
Developing for MinIO Operator requires to have a Kubernetes environment due to the nature of the product itself.

Rancher Desktop using Docker engine, is an alternative to Docker Desktop (which requires subscription) and with few tweaks and considerations it can be a good replacement.

[Rancher Desktop](https://rancherdesktop.io/) creates the Virtual Machine needed to run the containers.

You can download the binaries but for Mac you still require a dockerd daemon and Virtual machine as per Docker [docs](https://docs.docker.com/engine/install/binaries/#install-client-binaries-on-macos):
> "The macOS binary includes the Docker client only. It does not include the dockerd daemon which is required to run containers."

**Note**: This assumes you are using Mac M2 Pro.

See also:
- [Developing MinIO Operator with Podman](https://github.com/cesnietor/dev-docs/wiki/Developing-MinIO-Operator-with-Podman)

Prerequirements:
- [MinIO Operator](https://github.com/minio/operator) cloned
- Uninstall or Stop and Quit Docker Desktop App.

## Installing Docker compose 
1. Install Rancher Desktop
See [instructions](https://rancherdesktop.io/) or use brew's cask or run:
```
brew install --cask rancher
```
2. Make sure you select to use `dockerd` as the container engine.
> Rancher Desktop already includes the docker-compose. In case this is not installed (by verifying with `which docker-compose`, follow the steps defined in **Installing docker-compose**).
3. Run Diagnostics on Rancher Desktop and fix the symlinks as appropiate. (Usually complains about docker-compose and docker-buildx).
e.g.:
```
ln -sfn ~/.rd/bin/docker-compose ~/.docker/cli-plugins/docker-compose
```
4. Configure Rancher's Virtual Machine to have at least 6Gb of memory and 2 CPUs.
<img width="407" alt="Screenshot 2023-04-24 at 9 53 48 PM" src="https://user-images.githubusercontent.com/11819101/234177795-21898d0d-0b07-4fd5-a11e-9b83c81f251d.png">

5. Disable Kubernetes in the UI
<img width="516" alt="Screenshot 2023-04-21 at 11 41 41 AM" src="https://user-images.githubusercontent.com/11819101/233711544-ca3e4f84-1427-4625-9d98-ef1b2821ac6c.png">

5. Restart Rancher Desktop.

That's it. You can now start your Kind cluster as usual.


## Installing docker-compose
1. Install Docker binaries (not same as installing Docker Desktop):
```
brew install docker docker-compose
```
2. Follow command's output instructions:
```
mkdir -p ~/.docker/cli-plugins
ln -sfn /opt/homebrew/opt/docker-compose/bin/docker-compose ~/.docker/cli-plugins/docker-compose
```

References: 
- https://dev.to/sergej_brazdeikis/install-docker-on-mac-m1-without-docker-desktop-k6o
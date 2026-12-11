[![Build and Push](https://github.com/mateuszdrab/docker-nextcloud-full/actions/workflows/build.yaml/badge.svg?branch=main)](https://github.com/mateuszdrab/docker-nextcloud-full/actions/workflows/build.yaml)

# docker-nextcloud-full

[ghcr.io/mateuszdrab/docker-nextcloud-full](https://github.com/mateuszdrab/docker-nextcloud-full/pkgs/container/docker-nextcloud-full)

Just a simple pipeline to build a Nextcloud docker image containing all dependencies (full): https://github.com/nextcloud/docker/tree/master/.examples/dockerfiles/full

There is no intention to make any changes to the container, 
It simply pulls the latest version of the repository, and builds the Dockerfiles provided by the Nextcloud team. 

> [!WARNING]  
> because upstream apache docker file is broken, this build is temporarily using a custom dockerfile to build the image, please refer to the folliwing [issue](https://github.com/nextcloud/docker/issues/2456) for more information.

## Usage 

Images are published to GitHub Container Registry: https://github.com/mateuszdrab/docker-nextcloud-full/pkgs/container/docker-nextcloud-full

`docker pull ghcr.io/mateuszdrab/docker-nextcloud-full:<tag>`

## Tags

Follows similar tagging and versioning scheme as the official repository.
To build a specific (including past) version, run the **Build and Push** workflow manually and enter only the version number (for example, `31.0.0`). Leave it blank to build the latest release. The workflow adds the Apache and FPM variants automatically.

examples:

`latest`, `apache`, `28.0.0`
`fpm-alpine`, `28.0.0-fpm-alpine`
`fpm`, `28.0.0-fpm`

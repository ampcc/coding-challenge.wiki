## Requirements
**Windows/MacOS:** <br>
Install Docker Desktop from the official [Docker website](https://www.docker.com/) and use the free licence.<br>
<br>
**Linux/Unix:** <br>
Install either the Docker Engine or also Docker Desktop from the official [Docker website](https://www.docker.com/).

## Build the images and start the container separately
First start Docker Desktop as it also starts the underlying Docker Engine. After that, you can use the docker commands inside your terminal.
<br>
This repo contains scripts (.bat for Windows and .sh for Linux/MacOS) to automatically build an image and start the container with the needed parameters.
<br>
On running these scripts you will be asked if you want to build a new image. This step is only necessary if you have changes in your source code or the Dockerfile. Otherwise you can skip it as this step could take a few minutes.

## Stopping a container and removing unused container/images
As with the previous section, there are also scripts to automatically stop a container and have the possibility to delete the container. But if any problems occcur one can always use the Docker Desktop GUI to delete any container/image manually.

## Handling the container with docker-compose
If you want to start both container, you can use the docker-compose.yml file in the root directory. This file starts both container in parallel, so the developer doesn't have to to that manually.
- To run the file, type the command `docker compose up` in the root directory. 
- To stop both container, type `docker compose down` in the root directory.
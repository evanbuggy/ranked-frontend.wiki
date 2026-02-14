We use Docker to containerize our frontend to aid in building and deployment. This page will be updated over time when necessary but for now will cover basic Docker commands to help you build an image and run a container.

# Installing Docker

Even if you are on Windows using WSL, install Docker Desktop through Windows as it works alongside WSL. Docker Desktop will make the installation process easy and will install the Docker Engine for you. Get it from [here](https://www.docker.com/products/docker-desktop/).

# Docker commands

Docker Compose makes building and running easy. Simply use `docker compose up -d --build` and it should build your image and run the container. You can see the container visible via Docker Desktop.

<img width="1617" height="167" alt="image" src="https://github.com/user-attachments/assets/4fec2345-f0ab-4aff-abe3-b932aaff6737" />

You can use the command `docker compose down` to stop the containers. You can use the command `docker ps -a` to list all currently running containers.
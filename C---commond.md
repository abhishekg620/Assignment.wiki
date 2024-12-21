## 1. docker

Displays a list of available Docker commands.



2. docker --version

Shows the installed Docker version.



3. docker images

Lists all Docker images on your system.



4. docker pull <image-name>

Pulls a Docker image from a registry.



5. docker rmi <image-name>

Removes a Docker image.



6. docker run <image-name>

Runs a container from the specified image.



7. docker rm <container-name>

Removes a container.





---

Creating a Docker Image

1. Create a new directory:

mkdir Amar



2. Switch to the directory:

cd Amar



3. Use WSL (Windows Subsystem for Linux):

Open WSL terminal.



4. Create a Dockerfile:

touch Dockerfile

Edit it: vi Dockerfile



5. Sample Dockerfile content:

FROM ubuntu
MAINTAINER Amar
RUN apt-get update
CMD ["echo", "I am done!"]


6. Exit WSL:

Type exit.



7. Build the image:

docker build -t myfirstfile .



8. Run the image:

docker run myfirstfile





---

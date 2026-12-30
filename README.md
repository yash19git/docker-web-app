# Dockerized Web App

A static web page served by Nginx inside a Docker container.

**Tools:** Docker, Nginx, Linux, Git, Docker Hub

## Project structure
- `index.html`: the web page
- `Dockerfile`: instructions to build the image

## Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80

## How to build and run
docker build -t mywebapp:v1 .
docker run -d -p 8080:80 --name webapp mywebapp:v1

Open http://localhost:8080

## Docker Hub
docker pull yash19git/mywebapp:v1

## Screenshots
![Files](screenshots/01-files.png)
![Build](screenshots/02-build.png)
![Browser](screenshots/03-browser.png)
![Docker ps](screenshots/04-docker-ps.png)
![Push](screenshots/05-push.png)
![Docker Hub](screenshots/06-dockerhub.png)

## What I learned
- Writing a Dockerfile and building an image
- Running containers with port mapping
- Tagging and pushing images to Docker Hub

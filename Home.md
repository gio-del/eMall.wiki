# Installation Guide

## Simplest Way: Just use Docker
### Install Docker and Docker compose
Install Docker from [here](https://docs.docker.com/get-docker/)

At the end of the installation verify that everything is ok:
```cmd
docker-compose -v
```
```cmd
docker -v
```
You should see something like this: ![]('link all'immagine')

### Start the container
Now that you have Docker and Docker compose installed, clone the repo and execute the following commands:
```cmd
cd ITD
docker-compose build
docker-compose up
```

In the log of the docker container when you see 'Database is ready to accept connection' means that the web app is ready.




Navigate to http://localhost:5173/home and enjoy

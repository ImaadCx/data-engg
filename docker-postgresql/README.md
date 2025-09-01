# Docker and Postgres
## Docker 
![Docker Logo](https://img.shields.io/badge/docker-257bd6?style=for-the-badge&logo=docker&logoColor=white)

Docker is a service which allows us to run apps and services on containers and manage these said containders.

_Containers_ are basic blocks in which an app and its dependencies will be installed 

To Install docker on windows I simply installed Docker Desktop and Enabled Virtualization on my BIOS

To check Installation I used the bash command :
```
docker --version
```
### Dockerfile
Dockerfile is very important - Docker uses these dockerfiles to create custom containers according to the information in the Dockerfile

So you can create a Python image which has pandas already installed in wit with Postgres Server (Which I am going to do here)


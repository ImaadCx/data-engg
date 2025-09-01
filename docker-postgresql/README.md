# Docker and Postgres
## Docker ![Docker Logo](https://img.shields.io/badge/docker-257bd6?style=for-the-badge&logo=docker&logoColor=white)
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

## Postgres ![Postgres Logo](https://img.shields.io/badge/postgresql-4169e1?style=for-the-badge&logo=postgresql&logoColor=white)
We know it , we love it. Postgres is a SQL based Database and imo it needs no introduction in this field.Instead of running Posty boi locally I am gonna run it on docker. There are many ways to do this. Dockerfile or just go full cmd mode and do it on shell
```
docker run -it \
    -e POSTGRES_USER = 'root' \ 
    -e POSTGRES_PASSWORD = 'root' \
    -e POSTGRES_DB = 'ny_taxi' \
    -v /d/Projects_and_courses/Projects/data-engg/docker-postgresql/docker-container:var/lib/postgressql/data \ 
    -p 3301:3301 \
    postgres:13
```
Here '-e' means I am defining a ENVIRONMENT VARIABLE . '-v'  defining a VOLUME on my local machine which will be used by the virtual machine. "-p" is port in similar fashion

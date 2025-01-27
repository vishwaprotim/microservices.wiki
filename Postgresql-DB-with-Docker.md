Follow the steps below to install and run postgreSQl with Docker. Once running, to connect with postgres you can use psql or any DB client (DBreaver or [DbVisualizer](https://www.dbvis.com/download/))

## Steps
1. Pull the latest postgres image from docker hub:
```bash
docker pull postgres
```
3. You can verify the images by:
```bash
docker images
```
4. Now we will create a container volume for postgres to store its data:
```bash
docker volume create postgres-data
```
5. Verify that the volume has been created using
```bash
docker volume ls
```
6. Now we create the docker container using the above image and volume:
```bash
docker run --name postgres-container -e POSTGRES_PASSWORD=password -p 5432:5432 -v postgres-data:/var/lib/postgresql/data -d postgres
```
- --name = name of the container
- -e = environment
- -p = port, default is 5432
- -v = volume name, along with mount point
- -d ‎ =  run it as a daemon or a background process
7. You can check the container is running by:
```bash
docker ps
```
8. Connect to your postgres server
```bash
docker exec -it postgres-container psql -U postgres
```
- exec is used to execute a command inside a container
- Here we are executing psql terminal inside the postgres-container using arguments -U postgres
- As we all know, -U is the username flag, which is the default super user postgres

10. To stop the container
```bash
docker stop postgres-container
```
11. Remove docker container
```bash
docker rm postgres-container
```
12. Remove docker image and volume
```bash
docker rmi postgres
docker volume rm postgres-data
```


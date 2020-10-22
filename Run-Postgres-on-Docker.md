## Steps for starting up Docker for PostgreSQL
##### Last updated: 16.10.20 

### Installation

+ Refer [this guide](https://docs.docker.com/engine/install/) for installation steps depending on your OS: 

+ After installing Docker in your PC, open Powershell in Windows through administrator mode, or terminal in Linux (Use sudo before every command) or refer [this guide](https://docs.docker.com/engine/install/linux-postinstall/) to run docker as non-rot user in Linux.

### Setup

+ Start by pulling the official postgres image from docker hub. 

```bash
$ docker pull postgres:13-alpine
```

+ This above command will download and extract the Postgres 13 alpine image in your system.

```bash
$ docker run --name some-postgres -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres:13-alpine 
```

+ This will start a postgres instance in a new docker container
    - with name `some-postgres` and password `mysecretpassword` 
    - from your `postgres:13-alpine` image,
    - set the `POSTGRES_PASSWORD` environment variable which would be used by postgres as the default password
    - and forward the port `5432` from the docker container to the host machine.

+ Running the above command will generate a long uuid which is your `CONTAINER ID`. 

### Testing

+ Use `docker images` to **list all the images** in your system. Using this command you can also view the `IMAGE ID` also of all the images.

+ Run `docker ps` to list all the **active containers**. There you will also find the `CONTAINER ID`. 

To **attach** to your running postgres container run the following commands: 

```bash
docker exec –it some-postgres bash
```
+ This will attach your current shell to your postgres container shell.

```bash
$ su postgres  
$ psql 
```
+ Running the above commands will change the current user to `postgres` and run the `psql` client.

You can now run the database queries you want to run, like `create database db`.

+ To see the connection info, run `\conninfo`.

### Interfacing
Your docker container with PostgreSQL is now up and running.
To connect to this instance from other applications use
```jsonc
{
    // host maybe different if you are using a docker container
    "host":"localhost",
    "port":5432,
    "username":"postgres",
    "password":"mysecretpassword"
}

```
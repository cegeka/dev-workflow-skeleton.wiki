DWS is a composition of three different containers: database, back-end and front-end. Each of these containers is a running instance of a [Docker](https://www.docker.com/) image. The images are built based on [Dockerfiles](https://docs.docker.com/engine/reference/builder/) which contain the definition of everything needed in each container.

The Jenkins server is also a Docker container which is built based on a Dockerfile containing all necessary configuration for the Jenkins server. Best practices on writing Dockerfiles can be found [here](https://docs.docker.com/engine/articles/dockerfile_best-practices/).

## [Database](https://hub.docker.com/_/postgres/)
The DWS database image is based on the official [PostgreSQL](http://www.postgresql.org/) [9.5.0](http://www.postgresql.org/docs/9.5/static/index.html) [docker image](https://hub.docker.com/_/postgres/).

The following environment variables can be used to configure the image.
* `POSTGRES_USER`  
Name of the superuser to create, `postgres` if not defined.
* `POSTGRES_PASSWORD`  
Password for the created superuser, `mysecretpassword` if not defined.
* `POSTGRES_DB`  
Name of the database to create, `POSTGRES_USER` value if not defined.
* `PGDATA`  
Location of the databse files, `/var/lib/postgresql/data` if not defined.
initdb

When the superuser and database are created, `sql` files and scripts in `/docker-entrypoint-initdb.d` folder will be executed to further configure the database before starting the service. The files will be executed in alphabetical order. The `sql` files will be executed by `POSTGRES_USER`. It is best to run all [`psql`](http://www.postgresql.org/docs/9.5/static/app-psql.html) as `POSTGRES_USER` because it can connect without a password in the container.

The DWS Dockerfile shown below describes a Postgres 9.5.0 Docker image with a `dws` database and a regular user with as username and password `dws`.

``` bash
# Dockerfile
FROM postgres:9.5.0

ENV POSTGRES_USER=postgres 
ENV POSTGRES_PASSWORD=secret 
ENV POSTGRES_DB=dws

COPY init.sh /docker-entrypoint-initdb.d/
```

``` bash
# init.sh
psql -U $POSTGRES_USER -w 
     -c "CREATE USER dws WITH ENCRYPTED PASSWORD 'dws'" dws
```

## [Back-end](https://hub.docker.com/_/java/)
The DWS back-end is a Spring Boot application which provides REST services to retrieve pets and set up dates. The Maven build generates a fat jar containing DWS and all its dependencies. Executing the jar, using java 8, will start the embedded tomcat which is listening for requests on port 8080.

The DWS back-end images is based on a standard [java 8 Docker image](https://hub.docker.com/_/java/). Next it is possible to override the properties defined in the property file of the application using environment variables. This is especially useful to configure the database host. The fat jar is copied into the image and the port its listening on is exposed. At last an entrypoint is defined which will start the application when the Docker container is started.

``` bash
# Dockerfile
FROM java:8u66-jdk

ENV db.host dws_db_1:5432

COPY dws-jar/dws-rest.jar /usr/src/dws-rest.jar
WORKDIR /usr/src/

EXPOSE 8080

ENTRYPOINT ["java", "-jar" , "dws-rest.jar"]
```

## [Front-end](https://hub.docker.com/_/nginx/)
The DWS front-end exists of a set of `html`, `js` and `css` files. These files are hosted a `nginx`. All requests from the browser are sent to the `nginx` server. The server will then decide whether it can serve the data itself or proxy to request to the back-end.

The DWS front-end image is based on the standard [nginx 1.9.9 image](https://hub.docker.com/_/nginx/). The `dws_api_proxy` environment variable will be used as a proxy for a API calls received on nginx. All API calls will be proxied to the back-end container. 

The `nginx` base image will load all [configuration files](http://nginx.org/en/docs/) in `/etc/nginx/conf.d/` on startup. The files will be included in the main configuration file in an `http` block. The default configuration is removed and a DWS specific [configuration](https://www.nginx.com/resources/admin-guide/serving-static-content/) is added. DWS will listen to port 80 on localhost and serve all data in the `/data/dws/` folder. Request for `/api` will be [proxied](https://www.nginx.com/resources/admin-guide/reverse-proxy/) to `http://dws-backend` which is defined in `start.sh`. 

The start script will be executed when the docker container is started. In the startup script the `dws_api_proxy` environment variable is read and added to the start of the `/etc/nginx/conf.d/dws.conf` file as upstream server. It would also be possible to use the environment variable in the nginx configuration file using [`lua` or `perl` modules](https://docs.apitools.com/blog/2014/07/02/using-environment-variables-in-nginx-conf.html). But those modules aren't available by default.

``` bash
# Dockerfile
FROM nginx:1.9.9

ENV dws_api_proxy dws_back-end_1:8080

RUN rm /etc/nginx/conf.d/default.conf
COPY dws-dist/ /data/dws/
COPY dws.conf /etc/nginx/conf.d/

COPY start.sh /usr/bin/start.sh
CMD ["/bin/bash", "/usr/bin/start.sh"]
```

``` bash
# dws.conf
server {

    server_name     localhost;
    listen          80;
    root            /data/dws;
    
    location / {        
        index  index.html;
    }

    location /api {
        proxy_pass http://dws-back-end;
    }
}
```

``` bash
# start.sh
(echo "upstream dws-back-end { server $dws_api_proxy; } " 
        && cat /etc/nginx/conf.d/dws.conf) > /tmp/dws.conf
mv /tmp/dws.conf /etc/nginx/conf.d/dws.conf
nginx -g "daemon off;"
```

## Jenkins

## Network
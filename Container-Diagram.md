![Container Diagram](https://docs.google.com/drawings/d/1UA0DDq5u_wBi-_2BmVs0O9-6KsmOy_umpnMyLjZ9I9o/pub?w=961&amp;h=1429)

PetCupid is built out of three different containers. When a pet enthusiast uses the application in the browser, he's communicating with the front-end container. The front-end container is responsible for serving the Angular app and is running in an [NGINX](https://www.nginx.com/) docker container.

To retrieve pets or register dates with pets the front-end communicates with the back-end. The back-end provides a REST interface with this functionality and runs on a embedded [tomcat](http://tomcat.apache.org/) in a docker container.

The third container is the database container which stores all pets and dates. The back-end interacts with the database using jdbc. The [Postgres](http://www.postgresql.org/) database also runs as a docker container.
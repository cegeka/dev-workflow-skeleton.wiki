[![Container Diagram](https://docs.google.com/drawings/d/1UA0DDq5u_wBi-_2BmVs0O9-6KsmOy_umpnMyLjZ9I9o/pub?w=961&amp;h=1429)](https://camo.githubusercontent.com/e320cf2a6dd2682397962eac3f8bd1c587e7e859/68747470733a2f2f646f63732e676f6f676c652e636f6d2f64726177696e67732f642f313155384465776f356c2d36466270457072754c4c457274685f43706a39356d77337357706663574a5368732f7075623f773d35363126616d703b683d353336)

PetCupid is built out of three different containers. When a pet enthusiast uses the application in the browser, he's communicating with the frontend container. The frontend container is responsible for serving the Angular app and is running in an [NGINX](https://www.nginx.com/) docker container.

To retrieve pets or register dates with pets the frontend communicates with the backend. The backend provides a REST interface with this functionality and runs on a embedded [tomcat](http://tomcat.apache.org/) in a docker container.

The third container is the database container which stores all pets and dates. The backend interacts with the database using jdbc. The [Postgres](http://www.postgresql.org/) database also runs as a docker container.
## Database

``` bash
# Dockerfile
FROM postgres:9.4.5

ENV POSTGRES_USER=postgres POSTGRES_PASSWORD=secret POSTGRES_DB=dws

COPY init.sh /docker-entrypoint-initdb.d/
```

``` bash
# init.sh
psql -U $POSTGRES_USER -w 
     -c "CREATE USER dws WITH ENCRYPTED PASSWORD 'dws'" dws
```
## Back-end

## Front-end

## Jenkins
## Upgrade instructions

:warning: Commands below expect a MapX stack running with docker-compose :warning:

1. Shutdown services
```sh
# Scale to 0 all services that require postgres
docker-compose up -d --scale app=0
docker-compose up -d --scale api=0
docker-compose up -d --scale geoserver=0
```

2. Export dump

```sh
docker-compose exec pg pg_dumpall -U postgres | gzip > {filename.gz}
```

3. Move the postgres data folder

The data folder of postgres must be empty when the volume is imported in the new container. That folder could be moved or simply removed.

```sh
# Shut down postgres, too
docker-compose up -d --scale pg=0
# Move the folder using a base image. Shared volume name depend on your config: `docker volume list`
docker run --rm -v {your shared volume name}:/shared alpine:3.12 mv /shared/postgres /shared/postgres_orig

# Alternative, if shared from a folder named "_shared"
docker run --rm -v $(pwd)/_shared:/shared alpine:3.12 mv /shared/postgres /shared/postgres_orig
```

4. Update Docker image in docker-compose.yml

```yml
...
  pg: image: postgis/postgis:12-3.0-alpine
...
```

5. Restart pg service and reimport dump

```sh
# Apply change in detached mode
docker-compose up -d
# Pipe decompressed sql to psql. (-T = no TTY)
gunzip < {filename.gz} | docker-compose exec -T pg psql -U postgres -d mapx
```

6. Restart all services

```sh
docker-compose restart
```

## Known Issues / Errors

When You encounter errors due to PostGIS upgrade:

```sh
ERROR: could not get commit timestamp data
HINT: Make sure the configuration parameter "track_commit_timestamp" is set.
```

Run:
```sh
docker-compose exec pg psql -U postgres
> ALTER SYSTEM SET track_commit_timestamp = 'on';
> \q
docker-compose restart
```
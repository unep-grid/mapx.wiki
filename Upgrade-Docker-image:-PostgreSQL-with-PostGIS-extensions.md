## Upgrade instructions

:warning: Commands must be executed with the full MapX stack, running with docker-compose. :warning:

1. Export dump

```sh
docker-compose exec pg pg_dumpall -U postgres | gzip > {filename.gz}
```

2. Move the postgres data folder

The data folder of postgres must be empty when the volume is imported in the new container. That folder could be moved or simply removed.

```sh
# shut down postgres to avoid read/write 
docker-compose up -d --scale pg=0
# Access to the folder using `app`. Any container, even empty, with access to the volume will do. 
docker-compose exec app /bin/bash
> mv /shared/postgres /shared/postgres_orig
> exit
```

3. Update Docker image in docker-compose.yml

```yml
...
  pg: image: postgis/postgis:12-3.0-alpine
...
```

4. Restart pg service and reimport dump

```sh
# Apply change in detached mode
docker-compose up -d
# Pipe decompressed sql to psql. (-T = no TTY)
gunzip < {filename.gz} | docker-compose exec -T pg psql -U postgres -d mapx
```

5. Restart all services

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
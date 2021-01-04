## Upgrade instructions

:warning: Commands must be executed with the full stack running. :warning:

1. Export dump

```sh
docker-compose exec pg pg_dumpall -U postgres | gzip > {filename.gz}
```

2. Backup the postgres data folder (optional, in case no backup solution exists)

```sh
docker-compose up -d --scale pg=0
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
docker-compose up -d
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
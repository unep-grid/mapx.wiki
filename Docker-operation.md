Backup DB and restore

## Export dump:

```sh docker exec {container-id} pg_dumpall -U postgres | gzip > {filename.gz} ```


## Import dump:

- shut down postgres docker
- cd /postgres/
- mv data data.orig
- start postgres docker

```sh gunzip -c {filename.gz} | docker exec -t {container-id} psql -U postgres ```


# Backup DB and restore

## Export dump:

```sh docker exec {container-id} pg_dumpall -U postgres | gzip > {filename.gz} ```


## Reimport dump:

```sh gunzip -c {filename.gz} | docker exec -t {container-id} psql -U postgres ```

## Notes

The full process for reimporting data, depending on your install:

- Stop the MapX stack
- Move the postgres data folder or volume. Example, with folder: `cd /postgres/data && mv data data.orig`
- Restart db process, not the full stack. It will recreate a new empty volume or folder
- Reimport full dump (see command above)
- Restart others services : app, api, test, portainer, agent, etc..


## Download production download backup
```bash
heroku pg:backups:download --app crowdbreaks-prd
```
which downloads a file `latest.dump`.

## Import into local database
### With docker
Run application with `docker-compose up`. Then copy the dump into the container
```bash
docker cp latest.dump db:/latest.dump
```
Then restore it
```bash
docker exec -it db pg_restore -v --clean --no-privileges --no-owner -U postgres -d crowdbreaks_development /latest.dump
```
The steps can also be run together by running script in `scripts/restore_production_db_to_local.sh`:
```bash
source scripts/restore_production_db_to_local.sh
```

### Without docker
Make sure to have postgres running as a service in the background.
```
pg_restore -v --clean --no-privileges --no-owner -U postgres -d crowdbreaks_development latest.dump
```


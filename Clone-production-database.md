# Clone production database to development

## Download production download backup
```bash
heroku pg:backups:download --app crowdbreaks-prd
```
which downloads a file `latest.dump`.

## Import into local database
### With docker
Run application with `docker-compose up`. Then import using
```bash
docker exec -it db pg_restore -v --clean --no-privileges --no-owner -U postgres -d crowdbreaks_development latest.dump
```
### Without docker
Make sure to have postgres running as a service in the background.
```
pg_restore -v --clean --no-privileges --no-owner -U postgres -d crowdbreaks_development latest.dump
```


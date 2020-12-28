# Deploy to staging
On Heroku, we create a staging application `crowdbreaks-stg` and a production application `crowdbreaks-prd`. You can then set a git remote for staging:
```bash
heroku git:remote -a crowdbreaks-stg
```
This gives the following remotes
```bash
$ git remote -v
crowdbreaks-stg https://git.heroku.com/crowdbreaks-stg.git (fetch)
crowdbreaks-stg https://git.heroku.com/crowdbreaks-stg.git (push)
origin  git@github.com:crowdbreaks/crowdbreaks.git (fetch)
origin  git@github.com:crowdbreaks/crowdbreaks.git (push)
```
which allows to deploy using 
```bash
git push crowdbreaks-stg
```

# Deploy to production
You can deploy to production as described above. If you have [set up a Heroku pipeline](https://devcenter.heroku.com/articles/pipelines) you can deploy to production using
```bash
heroku pipelines:promote --app crowdbreaks-stg
```

# Addons
## Required add-ons
### Heroku Postgres
Postgres database using the `Hobby Basic` plan.
### Redis To Go
A Redis instance, used for caching (`Rails.cache`), Sidekiq Jobs, and ActionCable (see `config/cable.yml`). Currently we are using the `Micro` plan.
### Heroku Scheduler
A free add-on that allows you to schedule rake tasks (background jobs) at specific time intervals. Read more about the schuduler [here](Heroku-scheduler).
## Optional add-ons
### Rollbar
For error reporting.
### Papertrail
To search logs.
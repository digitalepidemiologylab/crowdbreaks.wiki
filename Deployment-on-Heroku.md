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

# Secrets
Make sure you have an active `application.yml`, by making a copy of the example file:
```bash
cp config/application.yml.example config/application.yml
```
You can either manually specify environment variables and secrets on the Heroku website, or push the secrets in `config/application.yml` to Heroku with the [Figaro gem](https://github.com/laserlemon/figaro):
```bash
# staging
figaro heroku:set -e staging --app crowdbreaks-stg
# production
figaro heroku:set -e production --app crowdbreaks-prd
```
# Services
## Mandrill
[Mandrill/Mailchimp](https://mailchimp.com/) is used to send sign-up and status update emails.
## AWS
AWS credentials are required for full functionality.
### S3
S3 is required for storing annotation dumps and certain assets. You may create a bucket for each environment.
### Elasticsearch service
Elasticsearch is run as a service on AWS. It is accessed via signed requests. Elasticsearch is part of the [crowdbreaks-streamer](https://github.com/crowdbreaks/crowdbreaks-streamer) pipeline.
## Recaptcha
Captcha can be activated in order to avoid annotations by automatic scripts.
## Twitter API keys
Twitter API keys are used to check whether a tweet is still available or has been deleted/protected. Providing Twitter API keys is optional but necessary for full functionality.

# Install
You can add the Heroku scheduler add-on via the Heroku website or by running
```
heroku addons:create scheduler:standard --app crowdbreaks-prd
```
# Configuration
You can configure the scheduler with
```
heroku addons:open scheduler --app crowdbreaks-prd
```
# Tasks
| Command | Frequency | Purpose |
| ------- | --------- | ------- |
| `rake watch_stream:check` | Every 10min | Read more [here](Watch-stream-task) |
| `rake sync_s3:run` | Hourly at :0 | Generates CSV dumps of annotation data uploads them to S3 |
| `rake status_mailer:weekly` | Daily at 07:00 UTC | Sends weekly activity emails |
| `rake status_mailer:daily` | Daily at 07:00 UTC | Sends daily activity emails |

## Setting up logstash

### Development (MacOSX)
```
brew install logstash
```
Run logstash from config file:

```
/usr/local
```

Run logstash as daemon:
```
brew tap homebrew/services
brew services start logstash
```
Logfile under: `/usr/local/var/log/logstash.log`




### Production (Ubuntu 16)

```
sudo apt-get update
sudo apt-get install default-jre
cd && sudo mkdir downloads && cd downloads
wget https://artifacts.elastic.co/downloads/logstash/logstash-5.4.0.deb
sudo dpkg -i logstash-5.4.0.deb
```

Configuration files to be put under `/etc/logstash/conf.d/`. Executable under `usr/share/logstash/bin/logstash`.

Start service (runs all files in the `conf.d` folder using:
`systemctl start logstash.service`

Check status using: 
`service logstash status`  

Server log can be viewed under: `/var/log/logstash/`

Stop service using: 
`systemctl stop logstash.service`


## Logstash config file
Basic config:
1. Collect full tweet objects based on keywords
2. Add project tag in Filter
3. Output to S3 and Redis (to be processed in crowdbreaks-flask-api)

S3 is set up to create a new file every day. The file format is json_lines (http://jsonlines.org/). The `prefix` field allows to create a subfolder for each project.

Example config:

Input config:
```
# en_project_vaccine_sentiment.conf
input {
  twitter {
    consumer_key => ***
    consumer_secret => ***
    keywords => ['vaccine', 'vaccination', 'vaxxer', 'vaxxed', 'vaccinated']
    languages => ['en']
    full_tweet => true
    ignore_retweets => true
    oauth_token => ***
    oauth_token_secret => ***
    tags => ["vaccine_sentiment"]
  }
}
```

```
# pipeline.conf
#######
# Inputs go in seperate files. This file contains filters and outputs only!
#######


filter {
  mutate {
    add_field => { "project" => "%{tags[0]}" }
  }
}
output {
  redis {
    host => "127.0.0.1"
    port => 6389
    data_type => list
    codec => "json"
    key => 'crowdbreaks:logstash'
    id => "%{id}"
    db => 0
    password => ***
  }
  
  s3 {
    access_key_id => ***
    secret_access_key => ***
    region => "eu-central-1"
    bucket => "crowdbreaks-prd"
    prefix => "tweets/%{project}/"
    time_file => 1440
    codec => "json_lines"
  }
}

```

## Launch script
The following script ensures that the index template is present on ES and indexes for each project have been created before logstash is run. In order to launch a new project
1. Create config file with name: `XX_index_name.conf` where `XX` is a two-letter language code (this might be used in the future for non-english templates, not yet implemented). If the index name starts with `project_...` the standard `project` mapping template will be used. Otherwise the `_default_` mapping will be used. This file will only contain the twitter input for logstash (subsequently merged with the `pipeline.conf` file). Make sure to add the project name in `tags` (which will be used for then index name creation and usage of the correct template).
2. On EC2 instance run `sudo bash /etc/logstash/launch.sh` 

Note: This is a quick and dirty script which will be changed when a proper set-up with rails is working.

```bash
#!/bin/sh
elasticsearch_host="http://search-crowdbreaks-dev-mr44uf7ey2tjbawudfdgd5jrxa.us-east-1.es.amazonaws.com"
template_name="project"
template_path="/etc/logstash/es_templates/"
template_file_name="project_template.json"
config_folder="/etc/logstash/conf.d/"

# make sure all templates are synced with the es_templates folder
echo -ne "Update templates...\r"
response=$(curl -XPUT -s $elasticsearch_host/_template/$template_name -d @$template_path/$template_file_name)
if [[ $response =~ '"acknowledged":true' ]]; then 
  echo "Update templates... successful"; 
else
  echo "Updating template not successful"
  return;
fi

# create index for each project
existing_indexes=$(curl -XGET -s $elasticsearch_host/_cat/indices | awk '{print $3}')
config_files=$(find $config_folder -type f -name "*.conf" -printf "%f\n")
for project_file in $config_files; do
  if [ $project_file != "pipeline.conf" ]; then
    project=${project_file#*_}; project=${project%.conf}
    exists=false
    echo -ne "Creating index $project...\r"
    for index in $existing_indexes; do
      if [ $index == $project ]; then
        echo "Creating index $project... not successful! Index $project already exists in ES."
        exists=true
        break
      fi
    done

    # if index does not alrady exist
    if [ "$exists" = false ]; then
      response=$(curl -XPUT -s $elasticsearch_host/$project)
      if [[ $response =~ '"acknowledged":true' ]]; then 
        echo "Creating index $project... successful!"
      else
        echo "Creating index $project... not successful! Elasticsearch response: $response"
      fi
    fi
  fi
done

# Launch service
echo "Do you want to launch logstash? (y/n) -- You need to be sudo for this"
read input_var
if [ $input_var == "y" ]; then
  echo "Starting logstash..."
  systemctl start logstash.service
elif [ $input_var == "n" ]; then
  echo "Quitting.";
else
  echo "Invalid answer. Quitting";
fi

```
## Setting up logstash

This is assuming you're on a Ubuntu 16 machine. For OSX use `brew install logstash`.

1. Install java 8  
`sudo apt-get update`  
`sudo apt-get install default-jre`

2. Download&install logstash binary  
`wget https://artifacts.elastic.co/downloads/logstash/logstash-5.4.0.deb`  
`sudo dpkg -i /path/to/deb/file`

Configuration files to be put under `/etc/logstash/conf.d/`. Executable under `usr/share/logstash/bin/logstash`.

3. Start service (runs all files in the `conf.d` folder using  
`systemctl start logstash.service`

4. Check status using  
`service logstash status`  
Server log can be viewed under `/var/log/logstash/`

5. Stop service using  
`systemctl stop logstash.service`


## Logstash config file
Basic config:
1. Collect full tweet objects based on keywords
2. Clone every event
3. Prune fields of cloned event to only leave certain fields (code is very hacky but seems to be the only way to do this. There is a prune filter plugin which allows whitelisting of fields but doesn't work for nested subfields. Therefore fields had to be removed individually).
4. Send full tweet object to S3
5. Send pruned (cloned) object to ES. 

Comments:
* S3 is set up to create a new file every day. The file format is json_lines (http://jsonlines.org/). The `prefix` field allows to create a subfolder for each project.
* Add mapping to ES before executing logstash using the command  
`$ curl -XPUT localhost:9200/_template/project -d @path/to/template.json` (or run `launch.sh` script, see below)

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
  clone {
    clones => [ "cloned" ]
  }
  if "cloned" in [type] {
    mutate {
      # NOTE: due to the logstash ruby event API not being able to remove subfields, those are individually removed here

      # remove single fields
      remove_field => ["contributors", "filter_level", "geo", "scopes", "is_quote_status", "@version", "possibly_sensitive", "truncated", "source", "display_text_range"]

      # remove all entities but hashtags
      remove_field => ["[entities][symbols]", "[entities][urls]", "[entities][user_mentions]", "[entities][media]"]

      # remove most of the user hash
      remove_field => ["[user][contributors_enabled]", "[user][created_at]", "[user][default_profile]", "[user][default_profile_image]", "[user][entities]", "[user][favourites_count]", 
        "[user][follow_request_sent]", "[user][following]", "[user][followers_count]", "[user][friends_count]", "[user][is_translator]", "[user][listed_count]", "[user][notifications]",
        "[user][profile_background_color]", "[user][profile_background_image_url]", "[user][profile_background_image_url_https]", "[user][profile_background_tile]", "[user][profile_banner_url]",
        "[user][profile_image_url]", "[user][profile_image_url_https]", "[user][profile_link_color]", "[user][profile_sidebar_border_color]", "[user][profile_sidebar_fill_color]", "[user][profile_text_color]",
        "[user][profile_use_background_image]", "[user][protected]", "[user][status]", "[user][statuses_count]", "[user][withheld_in_countries]", "[user][verified]", "[user][withheld_scope]",
        "[user][url]", "[user][utc_offset]"]

      # remove parts of the place hash
      remove_field => ["[place][attributes]", "[place][name]", "[place][url]"]
    }

    # remove all in_reply_to fields (only works for level-1 keys)
    ruby {
      code => "
        event.to_hash.keys.each { |k|
          event.remove(k) if k.start_with?('in_reply_to_')
          event.remove(k) if k.start_with?('quoted_status')
          event.remove(k) if k.start_with?('retweet')
          event.remove(k) if k.start_with?('favorite')
          event.remove(k) if k.start_with?('extended')
        }
      "
    }

    # in order to not store geo_shape (leads to high index size) remove and replace by geo_point + radius
    if ([place][bounding_box]) {
      ruby {
        code => '
          # transfor array of bigint into floats
          ev = event.get("[place][bounding_box][coordinates][0]")
          ev = ev.collect { |lon, lat| 
            [lon.to_f, lat.to_f]
          }  

          av_x = 0
          av_y = 0
          av_z = 0

          ev.each{ |lon_d, lat_d|
            # convert to radians
            lon = lon_d * Math::PI / 180.0
            lat = lat_d * Math::PI / 180.0

            # transform to cartesian coords and sum up
            av_x += Math.cos(lat) * Math.cos(lon)
            av_y += Math.cos(lat) * Math.sin(lon)
            av_z += Math.sin(lat)
          }

          # normalize
          num_points = ev.length
          av_x /= num_points
          av_y /= num_points
          av_z /= num_points

          # transform back to polar coordinates
          av_lat = (180 / Math::PI) * Math.atan2(av_z, Math.sqrt(av_x * av_x + av_y * av_y))
          av_lon = (180 / Math::PI) * Math.atan2(av_y, av_x)

          # add first coordinate to end in order to close the polygon (geo_json format requires this)
          ev.push(ev[0])

          # add geo_point field for middle of polygon
          av_location = [av_lon, av_lat]
          p "geo_shape is: ", ev
          p "average location is: ", av_location
          event.set("[place][average_location]", av_location)

          # calculate approximate radius if polygon is approximated to be a circle (obviously wrong but for small areas gives an ok estimate)
          # better would be to calculate area within polygon 
          radius = ((av_lon - ev.transpose[0].max).abs + (av_lat - ev.transpose[1].max).abs)/2
          event.set("[place][location_radius]", radius)
          p "approximate radius is: ", radius
          '
      }
      mutate {
        # afterwards remove bounding_box
        remove_field => ["[place][bounding_box]"]
      }
    } 
  }
}

output {
  if "cloned" in [type] {
    # send to Elasticsearch
    stdout { 
      codec => line {
        format => "Tweet by project %{project} sent to ES."
      }
    }
    elasticsearch {
      hosts => "search-crowdbreaks-dev-mr44uf7ey2tjbawudfdgd5jrxa.us-east-1.es.amazonaws.com:80"
        index => "project_%{project}"
        document_type => "tweet"
        document_id => "%{id}"
    }
  } else {
    # send to S3
    stdout { 
      codec => line {
        format => "Tweet by project %{project} sent to S3."
      }
    }
    s3 {
      access_key_id => "AKIAIFM334CPKDQQEBOQ"
      secret_access_key => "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"
      region => "eu-central-1"
      bucket => "crowdbreaks-dev"
      prefix => "tweets/%{project}/"
      time_file => 1440
      codec => "json_lines"
    }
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
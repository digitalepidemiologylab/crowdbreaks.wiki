# Setting up logstash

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


# Logstash config file
Basic config:
1. Collect full tweet objects based on keywords
2. Clone every event
3. Prune fields of cloned event to only leave certain fields (code is very hacky but seems to be the only way to do this. There is a prune filter plugin which allows whitelisting of fields but doesn't work for nested subfields. Therefore fields had to be removed individually).
4. Send full tweet object to S3
5. Send pruned (cloned) object to ES. 

Comments:
* S3 is set up to create a new file every day. The file format is json_lines (http://jsonlines.org/). The `prefix` field allows to create a subfolder for each project.
* Add mapping to ES before executing logstash using the command  
`$ curl -XPUT localhost:9200/_template/project -d @path/to/template.json`

Example config:
```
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
      hosts => "localhost:9200"
      index => "project_%{project}"
      template => "path/to/template.json"
      template_name => "project"
      document_type => "tweet"
      document_id => "%{id}"
    }
  } else {
  # Send full tweet as a backup to S3
    stdout { 
      codec => line {
        format => "Tweet by project %{project} sent to S3."
      }
    }
    s3 {
      access_key_id => ***
      secret_access_key => ***
      region => "eu-central-1"
      bucket => "crowdbreaks-dev"
      prefix => "projects/%{project}"
      time_file => 1440
      codec => "json_lines"
    }
  }
}

```
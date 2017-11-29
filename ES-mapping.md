```
{
  "template" : "project*",
  "version" : 1,
  "settings" : {
    "index.refresh_interval" : "5s"
  },
  "mappings" : {
    "tweet" : {
      "_all": {
        "enabled": false
      },
      "dynamic": false,
      "properties": {
        "@timestamp" : {
          "type" : "date"
        },
        "id": {
          "type": "long"
        },
        "entities" : {
          "properties" : {
            "hashtags" : {
              "properties" : {
                "text" : {
                  "type" : "text",
                  "fields" : {
                    "keyword" : {
                      "type" : "keyword"
                    }
                  }
                }
              }
            }
          }
        },
        "created_at": {
          "type": "date",
          "format": "EEE MMM dd HH:mm:ss Z yyyy"
        },
        "text": {
          "type": "text",
          "analyzer": "english"
        },
        "lang": {
          "type": "keyword"
        },
        "user": {
          "properties": {
            "name": {
              "type": "keyword"
            },
            "id_str": {
              "type": "keyword"
            },
            "screen_name": {
              "type": "keyword"
            },
            "lang": {
              "type": "keyword"
            },
            "description": {
              "type": "text",
              "analyzer": "english"
            },
            "geo_enabled": {
              "type": "boolean"
            },
            "time_zone": {
              "type": "keyword",
              "index": false
            },
            "location": {
              "type": "keyword"
            }
          }
        },
        "coordinates": {
          "type": "object",
          "dynamic": "true",
          "properties": {
            "coordinates": {
              "type": "geo_point"
            }
          }
        },
        "retweet_count": {
          "type": "integer"
        },
        "project": {
          "type": "keyword"
        },
        "tags": {
          "type": "keyword",
          "index": false
        },
        "place": {
          "properties": {
            "average_location": {
              "type": "geo_point"
            },
            "location_radius": {
              "type": "float"
            },
            "id": {
              "type": "keyword"
            },
            "place_type": {
              "type": "keyword"
            },
            "full_name": {
              "type": "keyword"
            },
            "country": {
              "type": "keyword"
            },
            "country_code": {
              "type": "keyword",
              "index": false
            },
            "place_type": {
              "type": "keyword",
              "index": false
            }
          }
        },
        "type": {
          "type": "keyword",
          "index": false
        },
        "timestamp_ms": {
          "type": "keyword",
          "index": false
        },
        "meta": {
          "dynamic": "true",
          "type": "object"
        }
      }
    }
  }
}

```



***
A few comments:
* The template is for tweets in English (make sure to change analyzer in `text` field for other languages
* All additional tweet related info should go into the `meta` field
* The `_id` field in ES has been set to the `id` of the tweet. This is done using the `document_id` option in logstash's elasticsearch plugin.
* All tweets contain a `project` field in case the indices will get merged at some point
* The `tags` field is an artefact created in logstash (using the `cloned` filter), can be ignored (haven't found a way to remove it)
* As far as I could see the `@timestamp` is equal to Twitter's `created_at` field. This seems to be the case when using the logstash twitter input plugin. However, if historic tweets are collected and sent to ES this won't be the case (which is why the `created_at` field was mapped nevertheless.)
* Visualization for `geo_shape` in Kibana possibly on it's way: https://github.com/elastic/kibana/pull/10937 At this point only visualization for `geo_point` (`coordinates` field) is supported.
* Place field (`geo_shape`) was removed (due to using excessive storage size) and approximated by calculating the center of the polygon and storing it under the `average_location` and `location_radius` field. The location radius gives an indication of the size of the place which was mentioned in the tweet.
* All template files go under `etc/logstash/es_templates`
***

The most recent template can be found in [crowdbreaks-flask-api](https://github.com/salathegroup/crowdbreaks-flask-api/tree/master/elastic_search/templates) github.

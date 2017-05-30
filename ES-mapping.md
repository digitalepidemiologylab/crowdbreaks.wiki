```
{
  "template" : "project*",
  "version" : 1,
  "settings" : {
    "index.refresh_interval" : "5s"
  },
  "mappings" : {
    "tweet" : {
      "dynamic": false,
      "properties": {
        "@timestamp" : {
          "type" : "date"
        },
        "id": {
          "type": "long"
        },
        "id_str": {
          "type": "text",
          "index": "not_analyzed"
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
          "type": "text",
          "index": "not_analyzed"
        },
        "user": {
          "properties": {
            "name": {
              "type": "text"
            },
            "id": {
              "type": "long"
            },
            "id_str": {
              "type": "text",
              "index": "not_analyzed"
            },
            "screen_name": {
              "type": "text",
              "index": "not_analyzed"
            },
            "lang": {
              "type": "text"
            },
            "description": {
              "type": "text",
              "analyzer": "english"
            },
            "geo_enabled": {
              "type": "boolean"
            },
            "time_zone": {
              "type": "text",
              "index": "not_analyzed"
            },
            "location": {
              "type": "text",
              "index": "not_analyzed"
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
          "type": "text"
        },
        "tags": {
          "type": "text"
        },
        "place": {
          "properties": {
            "bounding_box": {
              "type": "geo_shape",
              "tree": "quadtree",
              "precision": "1m",
              "coerce": true
            },
            "id": {
              "type": "text",
              "index": "not_analyzed"
            },
            "place_type": {
              "type": "text"
            },
            "full_name": {
              "type": "text"
            },
            "country": {
              "type": "text"
            },
            "country_code": {
              "type": "text"
            },
            "place_type": {
              "type": "text"
            }
          }
        },
        "type": {
          "type": "text",
          "index": "not_analyzed"
        },
        "timestamp_ms": {
          "type": "text",
          "index": "not_analyzed"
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
* As far as I could see the `@timestamp` is equal to Twitter's `created_at` field. This seems to be the case when using the logstash twitter input plugin. However, if historic tweets are collected and sent to ES this probably won't be the case (which is why the `created_at` field was mapped nevertheless.
* Visualization for `geo_shape` in Kibana possibly on it's way: https://github.com/elastic/kibana/pull/10937 At this point only visualization for `geo_point` (`coordinates` field) is supported
* All template files go under `etc/logstash/es_templates`
***

NOTE: Not used anymore, instead use API calls to the Flask API. This is just kept as a reference.

* Elasticsearch domain: crowdbreaks-prd
* AWS Region: Frankfurt (eu-central-1)
* Elasticsearch bare url: http://search-crowdbreaks-prd-orwuhh6oylaqcwcwq456ksdecq.eu-central-1.es.amazonaws.com/

#### Signed requests from Heroku 

- Via a signing gem and IAM user:
User gem `faraday_middleware-aws-signers-v4` which provides signed requests for AWS. Initializer for the Crowdbreaks::Client has to be done using the bare host url + port (80) like so:

```
Crowdbreaks::Client = Elasticsearch::Client.new(
  hosts: [
    {
      host: ENV["ELASTICSEARCH_HOST"],
      port: ENV["ELASTICSEARCH_PORT"]
    }
  ],
  transport_options: {request: {timeout: 10}}) do |f|
  f.request :aws_signers_v4, {credentials: Aws::Credentials.new(ENV["AWS_ACCESS_KEY_ID"], ENV["AWS_SECRET_ACCESS_KEY"]),
                              service_name: "es",
                              region: ENV['AWS_REGION']
  }
end

```

#### Kibana / Elasticsearch Web Console

- Via Nginx reverse proxy on the logstash box
- Access kibana via `http://elasticsearch.crowdbreaks.org/_plugin/kibana` and username/password

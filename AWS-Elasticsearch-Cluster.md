* Elasticsearch domain: crowdbreaks-prd
* AWS Region: Frankfurt (eu-central-1)
* Elasticsearch bare url: http://search-crowdbreaks-prd-orwuhh6oylaqcwcwq456ksdecq.eu-central-1.es.amazonaws.com/

### Access Required

#### Heroku 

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

NOTE: 
- Access from Heroku to Elasticsearch via Nginx proxy did not work (possibly a problem with the proxy config).
- Testing ES is possible under `/test` 

#### Kibana / Elasticsearch Web Console

- Via Nginx reverse proxy on the logstash box
- Access kibana via `http://elasticsearch.crowdbreaks.org/_plugin/kibana` and username/password

#### Logstash

- Via IP whitelisting for the logstash box
- From the EC2 we can directly curl the bare url 
- Logstash requires therefore no signing of requests and output traffic will be sent directly to the bare-url as follows: `hosts => "search-crowdbreaks-dev-mr44uf7ey2tjbawudfdgd5jrxa.us-east-1.es.amazonaws.com:80"`

### Security Policy Implemented

The Elasticsearch cluster will accept direct traffic only from:

- crowdbreaks-prd IAM user
- Logstash box


```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "",
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": "es:*",
      "Resource": "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd/*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "35.156.47.70/32"
        }
      }
    },
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::874942657130:user/crowdbreaks-prd"
      },
      "Action": "es:*",
      "Resource": "arn:aws:es:eu-central-1:874942657130:domain/crowdbreaks-prd/*"
    }
  ]
}
```
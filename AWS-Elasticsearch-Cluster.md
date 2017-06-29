* Elasticsearch domain: crowdbreaks-prd
* AWS Region: Frankfurt
* Elasticsearch bare url: http://search-crowdbreaks-prd-orwuhh6oylaqcwcwq456ksdecq.eu-central-1.es.amazonaws.com/

#### Security Policy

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
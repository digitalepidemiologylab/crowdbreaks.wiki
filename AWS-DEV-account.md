### AWS Assets for DEV

### Elasticsearch
ARN: ```arn:aws:es:us-east-1:874942657130:domain/crowdbreaks-dev   ```  
Elasticsearch console: http://search-crowdbreaks-dev-mr44uf7ey2tjbawudfdgd5jrxa.us-east-1.es.amazonaws.com/      
Kibana: search-crowdbreaks-dev-mr44uf7ey2tjbawudfdgd5jrxa.us-east-1.es.amazonaws.com/_plugin/kibana/     

### EC2

Server: crowdbreaks-logstash-dev    
DNS Name: ec2-52-57-239-79.eu-central-1.compute.amazonaws.com     
IP: 52.57.239.79    
ARN: arn:aws:ec2:eu-central-1:874942657130:i-0fd0ea865a1102515    

### IAM User 

ARN: arn:aws:iam::874942657130:user/crowdbreaks-dev     

### IAM Inline Policies

#### EC2
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1493896079000",
            "Effect": "Allow",
            "Action": [
                "ec2:RunInstances",
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ec2:TerminateInstances"
            ],
            "Resource": [
                "arn:aws:ec2:eu-central-1:874942657130:i-0fd0ea865a1102515"
            ]
        }
    ]
}
```

#### Elasticsearch Service
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1493725418000",
            "Effect": "Allow",
            "Action": [
                "es:*"
            ],
            "Resource": [
                "arn:aws:es:us-east-1:874942657130:domain/crowdbreaks-dev"
            ]
        },
        {
            "Sid": "Stmt1493725418020",
            "Effect": "Allow",
            "Action": [
                "es:ListDomainNames"
            ],
            "Resource": [
                "*"
            ]
        }
    ]
}
```

#### S3 Policy
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowListingOfAllBuckets",
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketLocation",
                "s3:ListAllMyBuckets"
            ],
            "Resource": "arn:aws:s3:::*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::crowdbreaks-dev"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::crowdbreaks-dev/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:*"
            ],
            "Resource": [
                "arn:aws:s3:::crowdbreaks-dev/*"
            ]
        }
    ]
}
```

#### On Bucket Policy
```
{
	"Version": "2012-10-17",
	"Id": "Policy1475226459696",
	"Statement": [
		{
			"Sid": "Stmt1475226430533",
			"Effect": "Allow",
			"Principal": {
				"AWS": [
					"arn:aws:iam::874942657130:user/crowdbreaks-dev"
				]
			},
			"Action": "s3:*",
			"Resource": "arn:aws:s3:::crowdbreaks-dev"
		}
	]
}
```

#### Bucket CORS
```
<!-- Sample policy -->
<CORSConfiguration>
	<CORSRule>
		<AllowedOrigin>*</AllowedOrigin>
		<AllowedMethod>GET</AllowedMethod>
		<MaxAgeSeconds>3000</MaxAgeSeconds>
		<AllowedHeader>Authorization</AllowedHeader>
	</CORSRule>
</CORSConfiguration>
```


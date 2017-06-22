

## Infrastructure

[[ AWS DEV account ]]   
[[ Production Infrastructure ]]

### Logstash Server 

Ubuntu 16.04.2 LTS   

http://www.devops-engineer.com/how-to-install-and-configure-logstash-in-aws/

- Download the .pem file from One Password to ~/.ssh/
- Change the permissions 
```
chmod 600 crowdbreaks-logstash-dev.pem 
```
- Create a config file at  ~/.ssh/config
```
host crowdbreaks-logstash-dev
  Hostname ec2-52-57-239-79.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks-logstash-dev.pem
```

Connect
```
ssh crowdbreaks-logstash-dev
``` 

Guide    
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html


AWS Elasticsearch Service    
https://aws.amazon.com/blogs/database/set-access-control-for-amazon-elasticsearch-service/     

https://gist.github.com/nakedible-p/ad95dfb1c16e75af1ad5    

 




## Infrastructure

[[ AWS DEV account ]]   
[[ Production Infrastructure ]]

### Logstash Server 

Ubuntu 16.04.2 LTS   

- Download the **crowdbreaks.pem** file from One Password to ~/.ssh/
- This **.pem** file is used for both DEV and PRD access
- Change the permissions 
```
chmod 600 crowdbreaks.pem 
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

 


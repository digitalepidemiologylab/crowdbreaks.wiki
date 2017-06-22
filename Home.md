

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
host crowdbreaks-logstash-prd
  Hostname ec2-35-156-47-70.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks.pem
```

Connect
```
ssh crowdbreaks-logstash-prd
``` 

Guide    
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html


AWS Elasticsearch Service    
https://aws.amazon.com/blogs/database/set-access-control-for-amazon-elasticsearch-service/     

https://gist.github.com/nakedible-p/ad95dfb1c16e75af1ad5    

 


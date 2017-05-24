Setting up logstash on Ubuntu 16 EC2 instance:

1. Install java 8  
`sudo apt-get update`  
`sudo apt-get install default-jre`

2. Download&install logstash binary  
`wget https://artifacts.elastic.co/downloads/logstash/logstash-5.4.0.deb`  
`sudo dpkg -i /path/to/deb/file`

Configuration files to be put under `/etc/logstash/conf.d/`. Executable under `usr/share/logstash/bin/logstash`.

3. Start service (runs all files in the `conf.d` folder using  
`systemctl start service.logstash`

4. Check status using  
`service logstash status`  
Server log can be viewed under `/var/log/logstash/`

5. Stop service using  
`systemctl stop service.logstash`
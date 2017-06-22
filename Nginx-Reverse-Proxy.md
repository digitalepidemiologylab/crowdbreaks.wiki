### Overview

The Nginx Reverse Proxy accepts traffic destined for the Elasticsearch cluster. The requests are authenticated via a password and transported over https. The Elasticsearch cluster is whitelisted to receive only internal AWS traffic from the EC2 Logstash Instance.

Any traffic sent to port logstash.crowdbreaks.org:9200 will be relayed to the Elasticsearch cluster and the results also routed via the same way. If this server becomes a bottleneck it will need to be increased in size or additional servers can be added and load balanced.

[[ Nginx Reverse Proxy Installation ]]   
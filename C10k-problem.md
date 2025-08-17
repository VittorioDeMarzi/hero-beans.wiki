**~: handle 10k concurrent users.**

Wikipedia says that nginx was created to solve the original C10k problem back in 1999.

### Steps to follow from this [article](https://medium.com/@yonixw/solving-the-c10k-challenge-in-easy-mode-with-elk-on-prem-b8b06131c8b2):
– quoted content is in _italic_ –

_To handle X amount of requests per second, higher than your digestive rate, spawn more severs to support your needs (behind a load balancer). Now you can use the recommended 3-node-setup(https://www.elastic.co/blog/found-elasticsearch-in-production#split-brains)_

Steps to measure & solve the C10k problem:
* _Build the minimal setup_
* _Using 1 request per user (1 iteration), with different time-span, find your system digestive rate._
* _Is it enough? (Can you spread the requests over time?)_
* _If not, multiply as needed and repeat those steps until satisfied._

Minimal setup:
* _nginx(Port forwarding) docker_
* _logstash (to handle JSON) docker_
* _elasticsearch (changed the [elasticsearch heap to 8 GB](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html#docker-cli-run-prod-mode)) docker_
* _4 vCPU_
* _16 GB RAM U_
* _Ubuntu 19_
* _take the biggest JSON expected for logstash to digest as the designated POST payload_
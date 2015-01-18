
# Ubuntu ElasticSearch installation

Alternatively see this [guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-couchdb-with-elasticsearch-on-an-ubuntu-13-10-vps) from Digital Ocean, on installing Elasticsearch on Ubuntu

If you have trouble getting the couch _river to work. see [Working-ES-Docker setup](Working-ES-Docker-setup)
or use a Docker container. See [How-to-setup-LbSearchex](How-to-setup-LbSearchex) under Docker setup

## Docker installation

```
sudo apt-get update
sudo apt-get install docker.io
```

## ElasticSearch installation
Start docker
`docker run -i -t ubuntu /bin/bash`

```
apt-get update
apt-get install -y vim curl wget
apt-get install -y openjdk-7-jre-headless
wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.4.2.deb
dpkg -i elasticsearch-1.4.2.deb
```

### Test in container console
`sudo service elasticsearch start/stop/restart/status

```
TODO
curl http://localhost:9200
curl http://127.0.0.1:9200

sudo vim /etc/elasticsearch/elasticsearch.yml
```

### Commit ES image

```
docker ps

CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
3885bba15f77        ubuntu:latest       /bin/bash           7 minutes ago       Up 7 minutes                            high_almeida
```

`docker commit <CONTAINER ID> elastic_search`

__Exit docker console__

Start image binding ES port to container localhost
`docker run -i -p 127.0.0.1:9200:9200 -t elastic_search /bin/bash`

Test CouchDB and ES connections, from host console.
Requires jq to be installed, `apt-get install -y jq`

`curl http://127.0.0.1:9200 | jq '.'`

```javascript
{
  "vendor": {
    "name": "Ubuntu",
    "version": "14.04"
  },
  "version": "1.5.0",
  "uuid": "edcd98fa7eeaf530620cc76ffdeca629",
  "couchdb": "Welcome"
}
```

`curl http://178.62.225.168:5984 | jq '.'`

```javascript
{
  "tagline": "You Know, for Search",
  "version": {
    "lucene_version": "4.10.2",
    "build_snapshot": false,
    "build_timestamp": "2014-12-16T14:11:12Z",
    "build_hash": "927caff6f05403e936c20bf4529f144f0c89fd8c",
    "number": "1.4.2"
  },
  "cluster_name": "elasticsearch",
  "name": "N'Garai",
  "status": 200
}
```

##Install the CouchDB River Plugin for ElasticSearch

```
/etc/init.d/elasticsearch stop
cd /usr/share/elasticsearch/
./bin/plugin -install elasticsearch/elasticsearch-river-couchdb/2.4.1
/etc/init.d/elasticsearch start
```

/var/log/elasticsearch

From docker console
```
# Example host_ip=http://178.62.225.168
curl -X PUT http://thomas:secret@178.62.225.168:5984/testdb
curl -X PUT 'http://178.62.225.168:5984/testdb/1' -d '{"name":"My Name 1"}'
curl -X PUT 'http://178.62.225.168:5984/testdb/2' -d '{"name":"My Name 2"}'
curl -X PUT 'http://178.62.225.168:5984/testdb/3' -d '{"name":"My Name 3"}'
curl -X PUT 'http://178.62.225.168:5984/testdb/4' -d '{"name":"My Name 4"}'
curl -X PUT 'http://178.62.225.168:5984/testdb/5' -d '{"name":"My Name 5"}'

curl -X DELETE '127.0.0.1:9200/_river/testdb

curl -X PUT '127.0.0.1:9200/_river/testdb/_meta' -d '{
  "type" : "couchdb",
  "couchdb" : { "host" : "178.62.225.168", "port" : 5984, "db" : "testdb", "filter" : null },
  "index" : { "index" : "testdb", "type" : "testdb", "bulk_size" : "100", "bulk_timeout" : "10ms" }
}'

curl -X PUT '127.0.0.1:9200/_river/job_reports/_meta' -d '{
  "type" : "couchdb",
  "couchdb" : { "host" : "sofa-staging.lokalebasen.dk", "port" : 5984, "db" : "job_reports", "filter" : null, "user" : "thomas", "password" : "secret" },
  "index" : { "index" : "job_reports", "type" : "report", "bulk_size" : "100", "bulk_timeout" : "10ms" }
}'


curl -XGET 'localhost:9200/test_db/_status'


"couchdb" : { "user" : "thomas", "password" : "secret" }

curl http://127.0.0.1:9200/testdb/testdb/_search?pretty=true

```

@sts to avoid the warning you can also edit /etc/default/elasticsearch to set MAX_MAP_COUNT with an empty value, no need to fix the startup script.

curl -XGET "http://127.0.0.1:9200/testdb/testdb/_search?pretty=true"

curl -X PUT 'localhost:9200/_river/lokals/_meta' -d '{
  "type" : "couchdb",
  "couchdb" : { "host" : "sofa-staging.lokalebasen.dk", "port" : 5984, "user" : "thomas", "password" : "secret", "db" : "lokals", "filter" : null },
  "index" : { "index" : "lokals", "type" : "lokal", "bulk_size" : "100", "bulk_timeout" : "10ms" }
}'
curl -X DELETE 'localhost:9200/_river/lokals/_meta'

/elasticsearch/bin/plugin -install elasticsearch/elasticsearch-river-couchdb/2.4.1

vim /elasticsearch/config/elasticsearch.yml
network.bind_host: localhost
apt-get install tmux
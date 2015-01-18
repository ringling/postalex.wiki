# Setup

## Environement
```
# Example
COUCH_SERVER_URL=http://127.0.0.1:5984
COUCH_USER=couch_user
COUCH_PASS=some_secret
ELASTIC_SERVER_URL=http://127.0.0.1:9200
```

## Boot2docker (OS X only)
**OS X boot2docker**
```
export DOCKER_TLS_VERIFY=1
export DOCKER_HOST=tcp://192.168.59.103:2376
export DOCKER_CERT_PATH=/Users/thomasringling/.boot2docker/certs/boot2docker-vm
boot2docker ip #=> 192.168.59.103 => VM_HOST_IP
```

## Couch setup

### Docker

#### klaemo/couchdb
This image is a CouchDB 2.0 dev release and therefore runs as a cluster (BigCouch)
```
docker pull klaemo/couchdb
docker run -d -p 15984:15984 -p 25984:25984 -p 35984:35984 --name couchdb klaemo/couchdb:2.0-dev
# Test
curl http://localhost:15984
curl http://localhost:25984
curl http://localhost:35984
```
<!-- klaemo/couchdb             2.0-dev -->

For the weakhearted, please use - https://registry.hub.docker.com/u/tutum/couchdb/
```
sudo docker pull tutum/couchdb
sudo docker run -d -p 5984:5984 - --name couchdb tutum/couchdb
```

### Create admin and users

`curl -X PUT http://COUCH_URL:5984/_config/admins/some_user -d '"secret_password"'`
E.g: `curl -X PUT http://192.168.59.103:15984/_config/admins/thomas -d '"secret"'`

curl -X DELETE http://thomas:"secret"@192.168.59.103:15984/_config/admins/thomas

### Synchronize with couchdb production image

Couchdb production image, is the database from which we replicate.
It's a full replication of the production couchdb, but with other access rights to allow _full_ replication including design docs and prevent destroying data by accident

* dk_locations
* se_locations
* events

```
curl -H "Content-Type:application/json" -XPOST http://thomas:secret@192.168.59.103:5984/_replicator -d '{"_id": "events_replication", "source": "http://thomas:secret@sofa.lokalebasen.dk:5984/events", "target":  "http://thomas:secret@192.168.59.103:5984/events", "create_target":  true, "continuous": true }'
```

```
curl -H "Content-Type:application/json" -XPOST http://thomas:secret@192.168.59.103:5984/_replicator -d '{"_id": "dk_locations_replication", "source": "http://thomas:secret@sofa.lokalebasen.dk:5984/dk_locations", "target":  "http://thomas:secret@192.168.59.103:5984/dk_locations", "create_target":  true, "continuous": true }'
```

```
curl -H "Content-Type:application/json" -XPOST http://thomas:secret@192.168.59.103:5984/_replicator -d '{"_id": "se_locations_replication", "source": "http://thomas:secret@sofa.lokalebasen.dk:5984/se_locations", "target":  "http://thomas:secret@192.168.59.103:5984/se_locations", "create_target":  true, "continuous": true }'
```

## ElasticSearch setup


### Docker setup

```
sudo docker pull dockerfile/elasticsearch
sudo docker run -d -p 9200:9200 -p 9300:9300 dockerfile/elasticsearch
```
`curl <VM_HOST_IP>:9200`

```
/elasticsearch/bin/plugin -install elasticsearch/elasticsearch-river-couchdb/2.4.1

vim /elasticsearch/config/elasticsearch.yml
network.bind_host: localhost
```

### Create mappings

* https://github.com/ringling/postalex/blob/master/docs/elastic_search/lease_mappings.js
* https://github.com/ringling/postalex/blob/master/docs/elastic_search/sales_mappings.js

### Create river
```json
curl -X PUT 'http://192.168.59.103:9200/_river/dk_locations/_meta' -d '{
  "type" : "couchdb",
  "couchdb" : { "host" : "192.168.59.103", "port" : 5984, "db" : "dk_locations", "filter" : null },
  "index" : { "index" : "dk_locations", "type" : "location", "bulk_size" : "100", "bulk_timeout" : "10ms" }
}'
```
```json
curl -X PUT 'http://192.168.59.103:9200/_river/se_locations/_meta' -d '{
  "type" : "couchdb",
  "couchdb" : { "host" : "192.168.59.103", "port" : 5984, "db" : "se_locations", "filter" : null },
  "index" : { "index" : "se_locations", "type" : "location", "bulk_size" : "100", "bulk_timeout" : "10ms" }
}'
```
**Test data**
```
curl -XGET '192.168.59.103:9200/dk_locations/_status'
# => "couchdb" : { "user" : "thomas", "password" : "secret" }
curl http://192.168.59.103:9200/dk_locations/location/_search?pretty=true
``


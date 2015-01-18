
## Config
curl http://thomas:secret@192.168.1.170:5984/_config | jq '.'

## Active tasks
curl http://thomas:secret@192.168.1.170:5984/_active_tasks | jq '.'


## Create database
```sh
curl -X PUT http://admin_user:admin_pass@COUCH_URL:5984/<DATABASENAME>

```

## Create/update server admin
```
curl -X PUT http://admin_user:admin_pass@COUCH_URL:5984/_config/admins/some_admin -d '"secret_password"'

```

## List admins
```sh
curl http://admin_user:admin_pass@COUCH_URL:5984/_config/admins
```

## Delete server admin
```sh
curl -X DELETE http://admin_user:admin_pass@COUCH_URL:5984/_config/admins/some_admin
```

## Create/update user
```sh
curl -X PUT http://admin_user:admin_pass@COUCH_URL:5984/_users/org.couchdb.user:test_user -d '{"name":"test_user", "password":"user_password", "roles":[], "type":"user"}' -H "Content-Type: application/json"
```

## List user
```sh
curl http://admin_user:admin_pass@COUCH_URL:5984/_users/_all_docs
```

## Delete user
```sh
curl -X DELETE http://admin_user:admin_pass@COUCH_URL:5984/_users/org.couchdb.user:test_user?rev=<REVISION>
```

## Setup user for secured database
```sh

# Create db
curl -X PUT http://thomas:secret@192.168.1.170:5984/secured_db

# Create db user
curl -X PUT http://192.168.1.170:5984/_users/org.couchdb.user:dbuser -d '{"name":"dbuser", "password":"password", "roles":[], "type":"user"}' -H "Content-Type: application/json"


# Update security object
curl -X PUT http://thomas:secret@192.168.1.170:5984/secured_db/_security -d '{"admins":{"names":[],"roles":[]},"members":{"names":["dbuser"],"roles":[]}}' -H "Content-Type: application/json"

# Get security object
curl http://thomas:secret@192.168.1.170:5984/secured_db/_security

# Show all docs
curl http://dbuser:password@192.168.1.170:5984/secured_db/_all_docs
```

##Cookie stuff
```sh
curl -v http://192.168.1.170:5984/_session -d '{"name":"dbuser", "password":"password"}' -H "Content-Type: application/json"

# response -> AuthSession=ZGJ1c2VyOjU0ODA2MDcxOkrglMUFmzZaPHgoDIJHDk6hZSPT

curl -v http://192.168.1.170:5984/secured_db/_all_docs --cookie AuthSession=ZGJ1c2VyOjU0ODA2MDcxOkrglMUFmzZaPHgoDIJHDk6hZSPT -H "X-CouchDB-WWW-Authenticate: Cookie" -H "Content-Type: application/x-www-form-urlencoded"

```

# Search
```sh

http://192.168.1.170:5984?startkey=["0bdf97bd-b78a-4721-9cdf-4e1d1b054e9d","08bf4f7a-b880-452c-8067-d4a2a426d04e"]&endkey=["' + prov_uuid + '",2014,' + end_week + ']&group=true


curl 'http://192.168.1.170:5984/dk_location_shown/_design/stats/_view/grp_provider_location_by_day?key=\["0bdf97bd-b78a-4721-9cdf-4e1d1b054e9d","08bf4f7a-b880-452c-8067-d4a2a426d04e"\]&group=true'

curl 'http://192.168.1.170:5984/dk_location_shown/_design/stats/_view/grp_provider_location_by_day?startkey=\["015149e5-1fba-4c2f-b52c-74b4a9dfbdf2","81eb1baf-c898-439d-89c5-b5d970259197","2000-01-01"\]&endkey=\["015149e5-1fba-4c2f-b52c-74b4a9dfbdf2","81eb1baf-c898-439d-89c5-b5d970259197","2020-01-01"\]&group=true'

curl 'http://192.168.1.170:5984/dk_location_shown/_design/stats/_view/grp_provider_location_by_day?startkey=\["3652d3bd-1220-4d11-a74b-d9c242a7de45","81eb1baf-c898-439d-89c5-b5d970259197","2000-01-01"\]&endkey=\["3652d3bd-1220-4d11-a74b-d9c242a7de45","81eb1baf-c898-439d-89c5-b5d970259197","2020-01-01"\]&group=true'

curl 'http://sofa-staging.lokalebasen.dk:5984/dk_location_shown/_design/stats/_view/grp_by_provider?key=\["3652d3bd-1220-4d11-a74b-d9c242a7de45"\]\&group=true'

curl 'http://192.168.1.170:5984/dk_location_shown/_design/stats/_view/grp_by_provider?startkey=\["3652d3bd-1220-4d11-a74b-d9c242a7de45","81eb1baf-c898-439d-89c5-b5d970259197","2000-01-01"\]&endkey=\["3652d3bd-1220-4d11-a74b-d9c242a7de45","81eb1baf-c898-439d-89c5-b5d970259197","2020-01-01"\]&group=true'

curl 'http://192.168.1.170:5984/dk_location_shown/_design/stats/_view/grp_by_provider?key="000a39c0-c47d-4819-8fa0-6a9e1fb938fd"&group=true'

curl 'http://192.168.1.170:5984/dk_location_shown/_design/stats/_view/week?startkey=\["00a39c0-c47d-4819-8fa0-6a9e1fb938fd",2010,1\]&endkey=\["00a39c0-c47d-4819-8fa0-6a9e1fb938fd", 2015, 56\]&group=true'


curl 'http://192.168.1.170:5984/dk_location_shown/_design/stats/_view/week?startkey=\["000a39c0-c47d-4819-8fa0-6a9e1fb938fd",2014,22\]&endkey=\["000a39c0-c47d-4819-8fa0-6a9e1fb938fd",2014,28\]&group=true'


curl 'http://sofa-staging.lokalebasen.dk:5984/dk_location_shown/_design/stats/_view/week?startkey=\["000a39c0-c47d-4819-8fa0-6a9e1fb938fd",2014,22\]&endkey=\["000a39c0-c47d-4819-8fa0-6a9e1fb938fd",2014,28\]&group=true'

```

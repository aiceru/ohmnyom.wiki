## FireStore
* `/users` : Collection of `user`s
* `/pets` : Collection of `pet`s

### Document `user`
|Key|Value|Extra|
|---|---|---|
|id|string|Doc ID|
|email|string|Index|
|name|string|
|password|string|
|photourl|string|
|oauthtype|oAuthType(enum)|Composite Index - oAuth|
|oauthid|string|Composite Index - oAuth|
|signedup|date|
|pets|list of string|list of pet id|

### Document `pet`
|Key|Value|Extra|
|---|---|---|
|id|string|Doc ID|
|name|string|
|adopted|date|
|kind|string|
|feeds|Collection of `feed`s|nested collection|

### Document `feed`
|Key|Value|Extra|
|---|---|---|
|feeded|date|timestamp, index|
|feeder|string| -> user id
|amount|double|
|unit|string|
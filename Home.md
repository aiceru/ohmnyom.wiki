## FireStore
* `/users` : Collection of `user`s
* `/pets` : Collection of `pet`s

### Document `user`
|Key|Value|
|---|---|
|id|string|
|email|string|
|name|string|
|password|string|
|photourl|string|
|oauthtype|oAuthType(enum)|
|oauthid|string|
|signedup|date|
|pets|[]string| -> slice of pet id

### Document `pet`
|Key|Value|
|---|---|
|id|string|
|name|string|
|adopted|date|
|kind|string|
|feeds|[]Feed| -> Collection of `feed`

### Document `feed`
|Key|Value|
|---|---|
|feeded|date| -> reversed timestamp
|feeder|string| -> user id
|amount|int|
|unit|string|
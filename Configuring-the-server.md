To configure the server, you need to create a ```JSON``` configuration file which specifies all the information needed to execute the server application.

The configuration consists of many sections that specifies how to configure each piece of the application.

## api-configuration

Addresses WebServer configuration to run the application and start answering requests.

### keys

* **host:** Host address (Ex.: "localhost", "0.0.0.0", ...)
* **port:** Port number to bind (Ex.: "80", "8080", "3000", ...)
* **private_key:** Text key used to encrypt data with security needs in requests (Ex.: "mykeyrocks1234")

## db-configuration

Addresses the information to connect to the database.

### keys

* **driver:** selects the database driver referred to your database choice (Currently only supports "mongodb")
* **host:** Database host address (Ex.: "localhost")
* **port:** Database port number (Ex.: "80", "27017", ...)
* **dbName:** Database name (Ex.: "my_db")
* **user:** Database user name (Ex.: "myuser")
* **pass:** Database user password (Ex.: "mysecretkey")

## methods

A list of the HTTP methods that should be accepted by the server.

Ex.:
```
{
...
"methods": ["GET", "POST", "PUT", "DELETE", "OPTIONS"]
...
}
```

## file-upload

Addresses the paths to store and retrieve the uploaded files.

### keys

* **path:** The path to the place where all the uploaded files should be stored. (Ex.: "/tmp/path/to/files/")
* **route:** The base route to where the HTTP requests must be sent to retrieve the files. (Ex.: "/static" stands for "http://www.myserverdomain.com/static/filename.jpg")

## users

Configures how the users have to be configured and inserted in the database.

### keys

* **collection:** The name of the collection which will save the users.
* **default-role:** The name of the pre-defined role(s) which every user will have when inserted. (Ex.: "admin")
* **roles:** List of the system available roles. (Ex.: ["user", "admin", "manager"])

## access-policy

Configure the access policy for every route in the server. Each route corresponds to a collection in the database.

### example

```
{
...
"access-policy": {

    "/my_custom_route": {
        "GET": {}
    }

},
...
}
```
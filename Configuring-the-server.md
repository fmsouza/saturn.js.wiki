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

WIP

## file-upload

WIP

## users

WIP

## access-policy

WIP
Sync Gateway is a secure web gateway application with synchronization, REST, stream, batch and event APIs for accessing and synchronizing data over the web. Sync Gateway enables, among other things, secure data replication between Couchbase Server and Couchbase Lite.

In our application, sync gateway provides two way synchronization between pouchdb and couchbase server.

### Getting started:

**Download Sync gateway :**  https://www.couchbase.com/downloads#couchbase-mobile

Before starting the sync gateway, make a json config file, let's name it config.json

```
{
    "adminInterface":"localhost:4985",
    "interface":"localhost:4984",
    "log":["*"],
    "databases": {
        "db": {
            "server":"http://localhost:8091",
	    "username":"username",
	    "password":"password",
	    "enable_shared_bucket_access":true,
	    "num_index_replicas":0,
            "sync":`
                function (doc) {
                    channel (doc.itemType);
                }
            `,
            "users": {
                "user1": {
                    "disabled": false,
		    "password":"root",
                    "admin_channels": ["*"]
                }
            }
        }
    },
    "CORS": {
        "Origin": ["http://localhost:4200"],
        "LoginOrigin": ["http://localhost:4200"],
        "Headers": ["Content-Type"],
        "MaxAge": 17280000
    }
}
```
The username and password the database are those that we registered in couchbase server with.
In order to access the sync gateway from angular app, we need to specify the origin of the requests, which is http://localhost:4200

The sync gateway creates **channels** on the basis of the business logic. Like in above example, we have created channels based on the type of document (itemType is a key in the document). We can create channels in any way we like and add the documents to them.


Users can be created in two ways, either by specifying in the config file or using the admin API that we will be working on shortly.

In order to start the sync gateway with our config file,reach the synn gateway and run the config file

_**~/Downloads/couchbase-sync-gateway/bin/sync_gateway ~/path/to/config.json**_

Now the sync gateway is up and is connected to couchbase server and pouch db and syncing has started working.

Once the server is up, you can see the documents as shown below:

![Sync-gateway](https://user-images.githubusercontent.com/20662733/83321290-32c28d00-a26c-11ea-858c-578cc914d9a7.png)


### Terminologies

In order to explain the following, lets consider a use-case.
We have a web app made with angular, which allows users to see only the food items they are interested in.
There are various categories of food items like dairy, fruits, vegetables, meats, snacks etc. If a user has a goal of losing weight, he will only consume food items with lesser calories like vegetables, fruits and meat. So he should only be shown those particular food categories. And if the admin logs in, he should be able to see everything. With this in mind, lets try to understand the following terminologies: 

**1. Channels :**

Sync Gateway uses channels to make it easy to share a database between a large number of users and control access to the database. Channels are the intermediaries between documents and users. Every document in the database belongs to a set of channels, and every user is allowed to access a set of channels.

In our example, the food categories can be channels. We can make channels based on the category of food item, and items belonging to a specific food category will be added to a particular channel. We can accomplish that using the sync function in config file.

You can check the channels as shown below:

![Channels](https://user-images.githubusercontent.com/20662733/83321319-73220b00-a26c-11ea-87be-cc3ca2e2dd57.png)



**2. Roles**

Roles are named collections of channels. Many channels can be assigned to a particular role.

In our example, the goal of a user can be made role, that is, we can create roles like lose-weight, gain-weight, gain-muscle etc. And to each role, we can assign channels, like fruits,etc., which are essentially food categories. So a role can only see the channels that it possesses.

Once a role is created, you can access it as follows:

![Roles](https://user-images.githubusercontent.com/20662733/83321370-d01dc100-a26c-11ea-8dc1-f641da4a5588.png)

**3. Users**

Users, as the name suggest, use the application. A user can be assigned one or more roles. So he will be able to see all the channels of that particular role.
In our example, a user Smith can be assigned a role of lose-weight, and he will only be able to see the food-items (channels) that will help him lose weight.

See how the whole use-case has been simplified using these features of sync-gateway.

You can see the users as follows:

![Users](https://user-images.githubusercontent.com/20662733/83321369-ce53fd80-a26c-11ea-8972-465deb5aafdc.png)

### Admin Rest API

The following endpoints help us do the admin functionality of sync gateway like handeling users, roles, etc.
There are a lot of admin functionalities, but we will discuss only two that concern us right now.
In case you want to explore all of them, visit https://docs.couchbase.com/sync-gateway/2.1/admin-rest-api.html#/

**Create a role**

In postman, send a post request to localhost:4985/database-name/_role and in the body,
```
{
  "name": "string",
  "admin_channels": [
    "string"
  ]
}
```
admin_channels is an array, so we can specify any number of channels to the role.

**Create a user**

In postman, send a post request to localhost:4985/database-name/_user and in the body,
```
{
  "name": "string",
  "password": "string",
  "admin_channels": [
    "string"
  ],
  "admin_roles": [
    "string"
  ],
  "email": "string",
  "disabled": false
}
```

### Public Rest API


**Create a user session**

We can use this API for user authentication. If the credentials provided in the request body are valid, the session is created with an idle session timeout of 24 hours, and Set-Cookie response header contains the session credentials. This stores the session id in browser, and is sent attached to subsequent requests, thus server only sends the data that is applicable to the user.

Send a post request to localhost:4984/database-name/_session with following body

```
{
  "name": "string",
  "password": "string"
}
```

The response body from server is

```
{
  "authentication_handlers": [
    "string"
  ],
  "ok": true,
  "userCtx": {
    "channels": {},
    "name": "string"
  }
}
```

Refer https://docs.couchbase.com/sync-gateway/current/rest-api.html#/session/post__db___session for more api end-points.
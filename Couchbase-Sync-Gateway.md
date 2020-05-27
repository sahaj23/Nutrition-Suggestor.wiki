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
        "health": {
            "server":"http://localhost:8091",
	    "username":"sahaj",
	    "password":"password",
	    "enable_shared_bucket_access":true,
	    "num_index_replicas":0,
            "sync":`
                function (doc) {
                    channel (doc.itemType);
                }
            `,
            "users": {
                "sahaj": {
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


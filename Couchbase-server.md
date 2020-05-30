Couchbase Server is a NoSQL document database for interactive web applications. It has a flexible data model, is easily scalable, provides consistent high performance and is capable of serving application data with 100% uptime.

In our application, couchbase server syncs with pouchdb on one end and relational databases on other, and we have consistent data in all of these databases when online. If the app goes offline, pouchdb stores the updates, and when the user goes online again, it syncs with couchbase server using the sync gateway.

### Getting Started

**Download Couchbase server  :**
_https://www.couchbase.com/downloads_

After downloading, start the couchbase server using following steps:

1. Select Start, select Run and then type Services.msc to open the Services management console.

2. Locate the Couchbase Server service and right-click.

3. Select Start or Stop as appropriate.

After the server is up, configure the server using the following steps:

1. Open a browser and navigate to http://hostname:8091/.

2. In the URL, hostname represents the name or IP address of the computer that hosts Couchbase Server. If Couchbase Server is running locally, enter localhost for the host name.

3. Click Setup new cluster.


![setup](https://user-images.githubusercontent.com/20662733/83321949-694ed680-a271-11ea-96df-8ded508d1935.png)



4. Give cluster name, and setup admin name and password.


![New Cluster](https://user-images.githubusercontent.com/20662733/83321955-79ff4c80-a271-11ea-8577-b733365f7eff.png)



5. Accept everything and complete.

6. Click buckets and add a bucket.


![addDataBucket](https://user-images.githubusercontent.com/20662733/83321964-90a5a380-a271-11ea-8a67-d379a479e915.png)


After the bucket has been added, it will be displayed as shown:


![Buckets](https://user-images.githubusercontent.com/20662733/83321966-9602ee00-a271-11ea-9960-5a338829cc58.png)



7. Congratulations for setting up the couchbase server. Now you can see the documents as shown


![Documents](https://user-images.githubusercontent.com/20662733/83321980-b9c63400-a271-11ea-8c23-e246e1666caa.png)


### Note: 
**A bucket is a logical collection of related documents in Couchbase, just like a database in RDBMS.**
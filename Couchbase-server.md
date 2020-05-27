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

4. Give cluster name, and setup admin name and password.

5. Accept everything and complete.

6. Click buckets and add a bucket.

7. Congratulations for setting up the couchbase server.

### Note: 
**A bucket is a logical collection of related documents in Couchbase, just like a database in RDBMS.**
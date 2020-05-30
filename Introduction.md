One of the most important aspect of an application is availability. The app must be available all the time, even when offline. So the purpose of this project is to make the app available online as well as offline all the time. For this, we've used some tools and softwares, like Pouchdb, couchbase nosql, sync gateway and angular to integrate all of them.

Couchbase server stores the data, that is always online and pouchdb stores it in the browser, online and offline both. In order to establish a two way sync, we use sync-gateway.


![Architecture](https://user-images.githubusercontent.com/20662733/83320950-b5961880-a269-11ea-8dd0-ad07f2d7070b.png)




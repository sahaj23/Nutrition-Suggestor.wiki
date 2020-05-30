
PouchDB is an open-source JavaScript database inspired by Apache CouchDB that is designed to run well within the browser.

PouchDB was created to help web developers build applications that work as well offline as they do online.
It enables applications to store data locally while offline, then synchronize it with CouchDB and compatible servers when the application is back online, keeping the user's data in sync no matter where they next login.

### Usage in project

In this project, pouchdb stores data in the browser itself, so that is available all the time to the user.

You can check the data in chrome by  _Right click -> Inspect -> Application -> IndexedDB_

In order to create a pouchDB database in the browser, we can simple use the following snippet (Note: We are using Angular, with typescript)

`database = new PouchDB("food-items");`

After the database is created, you can access it as shown below:



![PouchDB](https://user-images.githubusercontent.com/20662733/83321021-76b49280-a26a-11ea-911c-d52b74fbd5a5.png)



### CRUD

1. Create a document

   `create(employee) {  
    return this.pdb.post(employee);
}`


2. Get a particular document

   `public get(id: string) {
      return this.database.get(id);
     }`

3. Get all documents

    `
    public fetch() {
     return this.database.allDocs({include_docs: true});
}`

4. Update a document

   ```
     public put(id: string, document: any) {
      document._id = id;
      return this.get(id).then(result => {
          document._rev = result._rev;
          return this.database.put(document);
      }, error => {
          if(error.status == "404") {
              return this.database.put(document);
          } else {
              return new Promise((resolve, reject) => {
                  reject(error);
              });
          }
      });
     }



5. Delete a document

    `public delete(document:any) {  
    return this.database.delete(document);
}  `


### Two way syncing with remote data source (Couchbase sync gateway) 

The pouchdb and couchbase sync gateway will get replicated with following code snippet

```
   public sync(remote: string) { 
      let remoteDatabase = new PouchDB(remote);
    this.database.sync(remoteDatabase, {
        live: true
    }).on('change', change => {
        this.listener.emit(change);
    });
    }
```
where remote is the url for couchbase sync gateway database.

In order to subscribe to the listener in other files, in case some changes are made to database,

   `public getChangeListener() {
      return this.listener;
     }`

According to best practices, we should place all of the above functions in a service file.
So name the service file as pouchdb.service.ts (or any other name), and the contents will look like:

```
import { Injectable, EventEmitter } from '@angular/core'
import * as PouchDB from 'pouchdb/dist/pouchdb';
 
@Injectable()
export class PouchDBService {
 
    private isInstantiated: boolean;
    private database: any;
    private listener: EventEmitter<any> = new EventEmitter();
 
    public constructor() {
      if(!this.isInstantiated) {
        this.database = new PouchDB("food-items");
        this.isInstantiated = true;
     }
    }

    public fetch() { 
      return this.database.allDocs({include_docs: true});
    }
 
    public get(id: string) {
      return this.database.get(id);
    }
 
    public put(id: string, document: any) {
      document._id = id;
      return this.get(id).then(result => {
          document._rev = result._rev;
          return this.database.put(document);
      }, error => {
          if(error.status == "404") {
              return this.database.put(document);
          } else {
              return new Promise((resolve, reject) => {
                  reject(error);
              });
          }
      });
     }
 
    public sync(remote: string) { 
      let remoteDatabase = new PouchDB(remote);
      this.database.sync(remoteDatabase, {
        live: true
      }).on('change', change => {
        this.listener.emit(change);
      });
    }

    public getChangeListener() {
      return this.listener;
     }
 
}
``` 

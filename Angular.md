We are now learning how to integrate pouchdb, and sync gateway in an angular app.

1. Make sure you have node and npm installed on your device, https://nodejs.org/en/download/

2. Now install angular cli by running `npm install -g @angular/cli` in the terminal.

3. Create an angular project by typing `ng new PouchDBProject` in terminal.

4. Install pouchdb by typing `npm install pouchdb --save`

We have already discussed how to integrate pouchdb in angular, using the pouchdb.service.ts file.

In the component where you want to use the pouchdb service, include that in the constructor, and ngZone. We use NgZone to refresh the Angular 2 zone which sometimes gets bent out of shape when working with events and other kinds of listeners.

```
public constructor(private database: PouchDBService, private zone: NgZone) {}
```

In order to load the data, write the following code in ngOnInit

```
public ngOnInit() {
    this.database.sync("http://localhost:4984/example");
    this.database.getChangeListener().subscribe(data => {
        for(let i = 0; i < data.change.docs.length; i++) {
            this.zone.run(() => {
                this.people.push(data.change.docs[i]);
            });
        }
    });
    this.database.fetch().then(result => {
        this.people = [];
        for(let i = 0; i < result.rows.length; i++) {
            this.people.push(result.rows[i].doc);
        }
    }, error => {
        console.error(error);
    });
}
```

In the above code we are defining our remote Sync Gateway host and database name. It doesn't need to match that of our local database. We then subscribe to our listener and loop through the changes as they come in. All changes are added to the public array within an NgZone so they refresh on the screen.

Since change events only trigger as they happen, we need to fetch all the documents when we first initialize the application.

This much knowledge will help you make your own angular application, which supports online as well as offline usage.

### Sample Application

In this application, users will be registered by admin with certain roles like weight-loss, muscle-gain, etc. and these roles will have food categories as channels, like vegetables,fruits, meat, etc. 

The login page for user looks like:

![Login](https://user-images.githubusercontent.com/20662733/83321667-dad95580-a26e-11ea-96c8-34a8a5881a0c.png)

Once the user enters his credentials, and clicks login, a request will be sent to localhost:4984/database-name/_session with the credentials. Server will send a cookie if the credentials were correct, and browser will store the cookie and send to server with the subsequent requests till the user is logged in. Once the user logs out, we destroy the cookie and the indexed DB.

After a successful login, user will only be shown the documents which lie under his role, as shown below:

![Dashboard](https://user-images.githubusercontent.com/20662733/83321671-e62c8100-a26e-11ea-8f63-9edfc3b9ec58.png)

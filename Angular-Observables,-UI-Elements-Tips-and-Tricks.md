## Observables
Observables appear to so far play a significant role in developing out application. It is a way to enable asynchronous updating of template (html) as well as module (component) variables.

**Note**: Since it seems to be the convention, declare any observable as you would a variable, but then append '$' to the end ([search for 'prop$' here](https://toddmotto.com/angular-ngif-async-pipe)). For the example below, the convention is `user$: Observable<User>;` rather than `user: Observable<User>;`

For instance, let's say we want to retrieve the data associated with the current user (to determine if they are a volunteer or nonprofit). There are a few steps that actually need to be taken in order to retrieve a single document from Angular Firestore Database. 

See the following lines of code. (Please note that ' is supposed to be ` but the Wiki doesn't seem to like escape characters).
    
`user$: Observable<User>; // An instance of an observable of our implemented User object`      

`userData: User;` // This will be used to reference the actual user data retrieved from the observable in our component

`private linkRef: AngularFirestoreDocument<User>;` // Necessary for next line, not can get collection with AngularFirestoreCollection<Type>

`this.linkRef = this.afs.doc('users/${this.uid}');` // Pass in the AngularFirestore to the constructor as afs. Use the doc function and pass in the path to the document we want to get a reference for.

`this.user$ = this.linkRef.valueChanges();` // Now we have an observable that can notify subscribers of any changes

`this.user$.subscribe(userData => {` // userData is finally the data we want from Firestore. Note that the scope

    `console.log(userData);`        // of userData is restricted to inside these curly braces, unless we assign

    `this.userData = userData`      // it to a field variable.

`});`   

### Observable<Type>.subscribe()
It appears that when invoking the subscribe() method of an Observable, no matter where that method invocation takes place, it will be invoked. Be very careful of this. Bugs can present themselves by having odd flow of executions if one is not careful and puts these function invocations in ill-thought out places.      
                     
## Angular Async Template
The [tutorial here](https://coryrylan.com/blog/angular-async-data-binding-with-ng-if-and-ng-else) does a great job of explaining how to wait until the user data is retrieved from Firestore before updating the view. The following 
information is taken from the linked tutorial and shows how data binds between the component and the view/template (in an asynchronous manner), and also how to persist that data once loaded.

**Note** The scope of the user template variable declared below (with `let user`), is limited to the child elements of the div element. So, if another element is at the same level or a parent of the element with the *ngIf, then `user` will be undefined.

`<div *ngIf="user$ | async; let user; else loading">`

First we are using a traditional `*ngIf` in combination with the `async` pipe to show our element if the user is loaded.

Next is the `let user;` statement in the `*ngIf`. Here we are creating a local template variable that Angular assigns the value from the Observable. This allows us to interact directly with our user Object without having to use the `async` pipe over and over.

The last statement `else loading` tells Angular if the condition is not met to show the loading template. The loading template is denoted using the `ng-template` tag with a `#loading` template reference name.

`<template #loading>Loading User Data...</template>`

Angular template tags are not rendered in the browser until needed. When the user is not loaded Angular will show the loading template. Once loaded it will render the div element with the user content.

With this new syntax we can reduce the need of the async pipe.

### User Roles in Map Component
This can be relooked at, but currently this method of using `*ngIf="user | async; let user; else anonymous"` enables us to load one template if there is no user found (authState is null), and load another template if someone is signed in. Further, upon being signed in, the app can determine from the user observable whether they are a volunteer or a nonprofit and display the appropriate UI elements accordingly.

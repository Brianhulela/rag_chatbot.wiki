## Objective:

Create a [Firebase Firestore Database](https://firebase.google.com/docs/firestore) to store user information like their chat history and personal details.

* Implement the basic [CRUD](https://firebase.google.com/docs/database/web/read-and-write) functionality.
* Add [Authorization Security Rules](https://firebase.google.com/docs/rules/rules-and-auth) to restrict access to our database to authenticated users. Check this page out on the differences between [Authentication and Authorization](https://auth0.com/docs/get-started/identity-fundamentals/authentication-and-authorization).

This will allow us to specify which collections and documents users have access to and the actions they are allowed to perform on these collections. 

## Collections
These are the basic collections we need to create with the attributes. We may extend these collections or the attributes for more features and more advanced functionality.

**Users**
* `email`
* `photoURL`
* `displayName`
* `uid`

**Chat**
* `chatId`
* `uid`
* `createdAt`
* `updatedAt`
* `title`

**Messages**
* `messageId`
* `chatId`
* `createdAt`
* `message`
* `uid`
* `tokens`

## Tasks:

1. **Set Up Firestore**
* Initialize a Firestore Database from the Firebase Console and the collections/data models we are going to need including `Users`, `Chat` and the `Messages` collections.
* Implement the security rules to allow users to only read from their own documents and restrict the operations they can perform on these documents.

2. **Connect Firestore to React**
* Using the Firebase SDK in our React Application, we implement the functions required to perform the CRUD operations on database.

## Result:
* Users should be able to `Create`, `Read`, `Update` and `Delete` documents from the database.
* The app should be able to display chat messages, and users should be able to send and receive messages. Messages should be saved in Firestore and persist across sessions.
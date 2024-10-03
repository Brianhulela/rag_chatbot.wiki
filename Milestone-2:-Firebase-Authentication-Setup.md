## Objective:

Enable user authentication to allow secure access to the chatbot and store user-specific data like chat history. We use [Firebase Authentication](https://firebase.google.com/docs/auth) to handle our application's security.

## Tasks:

1. **Set Up Firebase Project**
* Create a Firebase Project from the [Firebase Console](https://console.firebase.google.com/u/0/).
* Once the Firebase Console has been created, we create a Web App to generate the configuration needed for our React App.

2. **Install Firebase in React**
* Install the Firebase SDK in our React Application using `npm install firebase`
* Add a `firebaseConfig.js` file which contains the firebase keys that link our Firebase App with our React App

3. **Add Firebase Authentication**
We implement the following authentication functionality:

* Sign up and sign in with email and password.
* Sign in with Google account
* Reset password

4. **Protect Routes**
We need to implement a `ProtectedRoute` in our application to prevent unauthenticated users from accessing the main pages of the application.

## Result:

* Users should be able to log in and access the chat page only after authentication. You should have a functional login screen that connects to Firebase for Google or email/password authentication.
* Users should be able to reset their password
* Users should be able to access the main pages of the app when authentication, but should not be able to access them if signed out or unauthenticated.
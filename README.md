# Cloud To-Do List

A simple web app for managing tasks in the cloud. Users create an account, sign in, and keep a personal to-do list that is stored online and updates in real time.

**🔗 Live demo: [abarqawi9.github.io/Cloud-Computing-To-Do-List](https://abarqawi9.github.io/Cloud-Computing-To-Do-List/)**

## Features

- **User accounts:** register and log in with an email and password
- **Personal task lists:** each task is linked to the user who created it
- **Real-time updates:** added and deleted tasks appear without refreshing the page
- **Cloud storage:** tasks are saved online, so they are there the next time you log in

## Built with

- **Front end:** HTML, CSS and JavaScript
- **Authentication:** Firebase Authentication
- **Database:** Cloud Firestore
- **Hosting:** GitHub Pages

## How it works

The app runs entirely in the browser and talks directly to Firebase, so there is no separate server to maintain. Firebase Authentication handles sign-in, and Firestore stores each task with its owner's user ID. A live listener keeps the list on screen in sync with the database.

## Run it locally

```bash
git clone https://github.com/ABarqawi9/Cloud-Computing-To-Do-List.git
```

Then open `index.html` in your browser. To use your own Firebase project, enable email/password sign-in and Firestore, then replace the `firebaseConfig` values at the top of `script.js`.

## Project structure

```
index.html   Page layout
style.css    Styling
script.js    Firebase setup, authentication and task logic
```

## Author

**Abdelrahman Barqawi** · [GitHub](https://github.com/ABarqawi9)

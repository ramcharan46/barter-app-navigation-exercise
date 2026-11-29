# Barter App — Navigation Exercise — PRO-C79

An Expo barter app snapshot with home and exchange screens for viewing and submitting items.

## Local setup

Use a Node.js and Expo toolchain compatible with the checked-in Expo SDK **36**. A current Expo Go client may require the project to be upgraded before it can load.

The entry point references `components/BottomNavigator` and `screens/LoginScreen`, which are missing. Restore the navigation and login modules or wire up the checked-in screens before starting.

Set up your own Firebase project and update [config.js](config.js) for the services used by the app. Enable email/password authentication for the sign-in flow. The source uses these Firestore collections: `exchange_requests`, `users`.

Run from the repository root.

```sh
npm ci
npm start
```

## Source guide

- [App.js](App.js) is the app entry point.
- [package.json](package.json) lists the Expo, React Native and related dependencies.
- Screens and navigation: [screens/Exchange.js](screens/Exchange.js), [screens/HomeScreen.js](screens/HomeScreen.js), [screens/WelcomeScreen.js](screens/WelcomeScreen.js).

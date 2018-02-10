Welcome to the beakr_mobile-app wiki!

Requirements

- NPM
- Cordova
- Ionic
- Android Studio
- Need to create a new emulator/have an android emulator up and running

## Step-by-step
- first install npm on your computer if you haven't already by running this command in your terminal

```
npm install npm@latest -g
```
- then run this command to install what you need to make the app

```
npm install -g cordova ionic
```
- create a folder and in terminal clone the repository into it.

```
git clone https://github.com/team-beakr/beakr_mobile-app.git
```
- cd into that repo and then create the mobile app.

```
ionic start beakr_mobile-app blank 
```
- when prompted "Install the free Ionic Pro SDK and connect your app?" select No
- Next cd into your new app

```
cd beakr_mobile-app blank
```
- Next you need to add android as a platform for your application

```
ionic cordova platform add android

```
- you should now have successfully created an ionic cordova android application!



Then run these commands to display your application on an emulator:
 #### Note: these commands must be run with an android studio emulator up and running.

```
cordova run 
```
or
```
ionic serve
```




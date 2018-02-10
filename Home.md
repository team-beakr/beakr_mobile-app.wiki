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
- Next you need to add android as a platform for your application
```
ionic cordova platform add android
```
- you should now have successfully created an ionic cordova android application!






Commands:

cd beakr_mobile-app (make sure you are in the ionic app folder within the base folder)

Then run these commands: 

cordova platform add android (Do this to compile everything)

cordova run (Running this command with an emulator open the app on the emulator)

Can also run (ionic serve) to running on a localhost port in browser
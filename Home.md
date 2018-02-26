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
cd beakr_mobile-app android_beakr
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

# Getting Changes/Making Changes
When making changes to submodules like andriod_beakr (where the ionic implementation lies) you need to push changes to that repo and then pull those changes in this outer one and push them as well.

While inside `andriod_beakr/`:
Make your changes like you would any other normal repo and push them.

Then `cd ..` into the outer repo and do a `git status` to see if the new changes appear as uncommitted. If they appear then push them like any other changes and that will update where the outer repo is pointing to the submodules' history.





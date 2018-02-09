Welcome to the beakr_mobile-app wiki!

Requirements

- NPM
- Cordova
- Ionic
- Android Studio
- Need to create a new emulator/have an android emulator up and running

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

Commands:

cd beakr_mobile-app (make sure you are in the ionic app folder within the base folder)

Then run these commands: 

cordova platform add android (Do this to compile everything)

cordova run (Running this command with an emulator open the app on the emulator)

Can also run (ionic serve) to running on a localhost port in browser
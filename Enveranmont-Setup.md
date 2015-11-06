##Windows
1. Download and Install [Ruby 2.1.7 64 bit](http://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.1.7-x64.exe) (If your computer is 32-bit click [here](http://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.1.7.exe))
  1. Make sure to check "Install PATH variables" otherwise you'll have to do it yourself.
2. Download [Ruby Dev Kit] (http://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-64-4.7.2-20130224-1432-sfx.exe)
3. Extract The DevKit to somewhere
  1. Navigate to DevKit folder and open a Command Window.
  2. Run `ruby dk.rb init` and `ruby dk.rb install` from that folder.
4. Run `gem install rails` to get Rails 4.2.4
6. Pull this project and navigate to the project folder and run `gem install connection_pool -v '2.2.0'` then `bundle install`
7. Try to run the project with the command `rails server` (while in the project folder).  If everything works, it should say "Running Server" and you should be able to open your browser and go to [localhost:3000](http://localhost:3000) or [127.0.0.1:3000](http://127.0.0.1:3000) and you should see a rails site.
8.  If you see that site, then everything went well.  If there was an error somewhere along the way, make sure all your PATH variables are set for Ruby and the DevKit.  If you run into some other error, try to debug it or ask in the chat for help.

##MacOS
Not needed since Vlad and Kon already have their environments setup.
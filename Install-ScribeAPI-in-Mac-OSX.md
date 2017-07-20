# ScribeAPI
***
This is a framework for crowdsourcing the transcription of text-based documents. This guide to setting up ScribeAPI in Mac OSX was taken from zooniverse's guide. If you want a more in-depth documentation concerning ScribeAPI, you can check it out [here](https://github.com/zooniverse/scribeAPI)

# Scribe Setup in OSX

1. Open Terminal, install Homebrew
   ```
   ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```

2. Install Git
   ```
   brew update
   brew install git
   git --version
   ```
   
3. Install RVM/Ruby/Rails
   ```
   curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --rails
   ```
   Quit and reload terminal, then install Ruby version 2.1.5
   ```
   rvm install 2.1.5
   rvm use 2.1.5 --default
   ```
   
4. Install and start MongoDB
   ```
   brew install mongodb
   mkdir -p /data/db
   chown `whoami`:admin /data/db
   mongod
   ```
   
5. Install node
   ```
   brew install node
   npm -v
   ```
   
6. Clone repository
   ```
   cd /your/web/apps/folder
   git clone https://github.com/zooniverse/scribeAPI.git
   cd scribeAPI
   ```
   
7. Install gems and modules
   ```
   bundle install
   npm install
   ```

8. Load a project (replace 'PROJECT_KEY' with the name of your project e.g. 'emigrant') and start your server
   ```
   rake project:load['cc-ing',workflows] #if necessary
   rake project:load['cc-ing']
   rails s
   ```
   Go to [http://localhost:3000/](http://localhost:3000/) in your browser


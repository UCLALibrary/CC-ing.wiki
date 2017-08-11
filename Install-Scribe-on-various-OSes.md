# ScribeAPI installation on MacOS, Linux (Ubuntu), and Windows
***


# Scribe Setup in OSX

This guide to setting up ScribeAPI in Mac OSX was taken from zooniverse's guide. If you want a more in-depth documentation concerning ScribeAPI, you can check it out [here](https://github.com/zooniverse/scribeAPI)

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

***

# Install and set up scribe in Ubuntu

## Install & Start MongoDB:
* Import key      

  ```bash
  sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
  ```

* Create a list file for MongoDB

  ```bash
  echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
  ```

* Update package list

  ```bash
  sudo apt-get update
  ```

* Install MongoDB package

  ```bash
  sudo apt-get install -y mongodb-org
  ```

* Create a configuration file

  ```bash
  sudo nano /etc/systemd/system/mongodb.service
  ```

* Paste the following contents in the file and save

  ```bash               
  [Unit]
  Description=High-performance, schema-free document-oriented database
  After=network.target

  [Service]
  User=mongodb
  ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

  [Install]
  WantedBy=multi-user.target
  ```

* Start the newly created service

  ```bash
  sudo systemctl start mongodb
  ```

* Check the service status

  ```bash
  sudo systemctl status mongodb
  ```

* The status should look something like this

  ```bash
  mongodb.service - High-performance, schema-free document-oriented database
     Loaded: loaded (/etc/systemd/system/mongodb.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2016-04-25 14:57:20 EDT; 1min 30s ago
   Main PID: 4093 (mongod)
      Tasks: 16 (limit: 512)
     Memory: 47.1M
        CPU: 1.224s
     CGroup: /system.slice/mongodb.service
             └─4093 /usr/bin/mongod --quiet --config /etc/mongod.conf
  ```

* Exit out of the status (use force quit if necessary)

* Enable automatically starting MongoDB

  ```bash 
  sudo systemctl enable mongodb
  ```

* Start MongoDB

  ```bash
  sudo service mongodb start
  ```

## Install RVM & Ruby:

  ```bash
  sudo apt-get install curl
  \curl -sSL https://get.rvm.io | bash
  source /home/`whoami`/.rvm/scripts/rvm
  rvm requirements
  rvm install 2.1.5
  rvm use 2.1.5 --default
  ```

## Install Node:

  ```bash
  sudo apt-get install nodejs
  sudo apt-get install npm
  npm config set registry http://registry.npmjs.org/
  ```

## Clone Project:

  ```bash
  git clone <Repository URL>
  cd <Location You Cloned CC-ing>/CC-ing
  cd scribeAPI
  ```

## Setup Gems and Modules

  ```bash
  gem install bundle # if you don't already have it
  bundle
  npm install
  ```

## Setup Project

  ```bash
  rake project:load['cc-ing',workflows] # if necessary
  rake project:load['cc-ing']
  ```
## Run Project

  ```bash
  rails s
  ```

***
# Scribe setup for Windows

This guide to setting up ScribeAPI in Windows was taken from zooniverse's guide. If you want a more in-depth documentation concerning ScribeAPI, you can check it out [here](https://github.com/zooniverse/scribeAPI)

# Download
***
* [Vagrant](https://www.vagrantup.com/downloads.html)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

# Setup
***
1. Create a new project directory, e.g. C:\projects
2. Open up command prompt as administrator, and initialize vagrant from project directory:
    
    ```bash
     cd /projects
     vagrant init hashicorp/precise32
    ```

3. Open that (__)Vagrantfile(__) in a text editor and uncomment/modify the following lines
    ```bash 
      config.vm.network "forwarded_port", guest: 3000, host: 3000 # Default Rails port
      config.vm.network "forwarded_port", guest: 27017, host: 27017 # Default Mongodb port
    ```
And add the following lines to enable symbolic links:
   

   
       config.vm.provider "virtualbox" do |v|
         v.customize ["setextradata", :id, "VBoxInternal2/SharedFoldersEnableSymlinksCreate/v-root", "1"]
       end
   

4. In terminal run `vagrant up` and `vagrant ssh`
5. Install git:

    ```bash 
      sudo apt-get update
      sudo apt-get install git
    ```
6. Install & start mongodb: 
   
       sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
       echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
       sudo apt-get update
       sudo apt-get install -y mongodb-org
       sudo service mongod start
   
7. Install RVM & Ruby:
    ```bash 
      sudo apt-get install curl
      \curl -sSL https://get.rvm.io | bash
      source /home/vagrant/.rvm/scripts/rvm
      rvm requirements
      rvm install 2.1.5
      rvm use 2.1.5 --default
    ```
8. Install Node:
    ```bash 
      sudo apt-get install nodejs
      sudo apt-get install npm
      npm config set registry http://registry.npmjs.org/
    ```  

9. Clone project:
     ```bash
      cd /vagrant
      git clone https://github.com/zooniverse/scribeAPI.git
      cd scribeAPI
     ```                 
10. Setup gems and modules:
    ```bash 
      bundle
      npm install
    ```
11. Setup your project (replace 'PROJECT_KEY' with the name of your project e.g. 'emigrant')
    ```bash 
      rake project:load['cc-ing',workflows] #if necessary
      rake project:load['cc-ing']
    ```
12. Run the server: `rails s`, and go to http://localhost:3000 in your browser.
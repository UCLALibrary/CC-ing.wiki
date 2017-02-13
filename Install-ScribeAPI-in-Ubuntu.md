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
  rake project:load['cc-ing', workflows] # if necessary
  rake project:load['cc-ing']
  ```
## Run Project

  ```bash
  rails s
  ```

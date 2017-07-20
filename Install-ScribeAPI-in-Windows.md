# ScribeAPI
***
This is a framework for crowdsourcing the transcription of text-based documents. This guide to setting up ScribeAPI in Windows was taken from zooniverse's guide. If you want a more in-depth documentation concerning ScribeAPI, you can check it out [here](https://github.com/zooniverse/scribeAPI)

# Download
***
* [Vagrant](https://www.vagrantup.com/downloads.html)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

# Setup
***
1. Create a new project directory, e.g. C:\projects
2. Open up command prompt as administrator, and initialize vagrant from project directory:
    `cd /projects
     vagrant init hashicorp/precise32 `

3. Open that (__)Vagrantfile(__) in a text editor and uncomment/modify the following lines
    ` config.vm.network "forwarded_port", guest: 3000, host: 3000 # Default Rails port
      config.vm.network "forwarded_port", guest: 27017, host: 27017 # Default Mongodb port`

And add the following lines to enable symbolic links:
    ` config.vm.provider "virtualbox" do |v|
        v.customize ["setextradata", :id, "VBoxInternal2/SharedFoldersEnableSymlinksCreate/v-root", "1"]
      end`

4. In terminal run (__)vagrant up(__) and (__)vagrant ssh(__)
5. Install git:

    ` sudo apt-get update
      sudo apt-get install git`

6. Install & start mongodb: 
    ` sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
     echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee 
/etc/apt/sources.list.d/mongodb.list
     sudo apt-get update
     sudo apt-get install -y mongodb-org
     sudo service mongod start`

7. Install RVM & Ruby:
    ` sudo apt-get install curl
      \curl -sSL https://get.rvm.io | bash
      source /home/vagrant/.rvm/scripts/rvm
      rvm requirements
      rvm install 2.1.5
      rvm use 2.1.5 --default`

8. Install Node:
    ` sudo apt-get install nodejs
      sudo apt-get install npm
      npm config set registry http://registry.npmjs.org/`

9. Clone project:
     `cd /vagrant
      git clone https://github.com/zooniverse/scribeAPI.git
      cd scribeAPI`

10. Setup gems and modules:
    ` bundle
      npm install`

11. Setup your project (replace 'PROJECT_KEY' with the name of your project e.g. 'emigrant')
    ` rake project:load['cc-ing',workflows] #if necessary
      rake project:load['cc-ing']`
12. Run the server: (__)rails s(__), and go to http://localhost:3000 in your browser.

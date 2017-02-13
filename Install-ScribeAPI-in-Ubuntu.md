## Adding MongoDB
* Import key      

        sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927

* Create a list file for MongoDB

        echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list

* Update package list

        sudo apt-get update

* Install MongoDB package

        sudo apt-get install -y mongodb-org

* Create a configuration file

        sudo nano /etc/systemd/system/mongodb.service

* Paste the following contents in the file
               
        [Unit]
        Description=High-performance, schema-free document-oriented database
        After=network.target

        [Service]
        User=mongodb
        ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

        [Install]
        WantedBy=multi-user.target

sudo systemctl start mongodb
sudo systemctl status mongodb
(force quit) Ctrl + C
sudo systemctl enable mongodb

(start mongodb)
sudo service mongodb start

##

 
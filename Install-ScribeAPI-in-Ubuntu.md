## Adding MongoDB
* sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
* echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
* sudo apt-get update
* sudo apt-get install -y mongodb-org
* sudo nano /etc/systemd/system/mongodb.service

* paste the following contents in the file
               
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

 
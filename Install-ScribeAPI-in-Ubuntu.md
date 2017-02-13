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

* Start the newly created service
        sudo systemctl start mongodb

* Check the service status

        sudo systemctl status mongodb

* The status should look something like this

Output

        ● mongodb.service - High-performance, schema-free document-oriented database
           Loaded: loaded (/etc/systemd/system/mongodb.service; enabled; vendor preset: enabled)
           Active: active (running) since Mon 2016-04-25 14:57:20 EDT; 1min 30s ago
         Main PID: 4093 (mongod)
            Tasks: 16 (limit: 512)
           Memory: 47.1M
              CPU: 1.224s
           CGroup: /system.slice/mongodb.service
                   └─4093 /usr/bin/mongod --quiet --config /etc/mongod.conf

(force quit) Ctrl + C
sudo systemctl enable mongodb

(start mongodb)
sudo service mongodb start

##

 
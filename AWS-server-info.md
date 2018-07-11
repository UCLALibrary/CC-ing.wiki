The server's public domain name is ec2-54-173-153-28.compute-1.amazonaws.com

Note that this can change if the server is rebooted, so if it's not reachable over the network, please contact Peter and ask him to check the AWS control console.

### Stats: 
it’s a t2.medium instance, with 2 vCPUs, 4 GB of RAM and 100 GB of storage. We can bump up these stats as necessary, but for now I think it should be sufficient to run a proof-of-concept Tesseract instance as well as a basic install of Scribe on it.

### Access:
You can access the server as user ‘ubuntu’ (which has sudo privileges) via the certificate (.pem) file. You’ll have to make sure that the file is only readable by you, i.e.:
$ chmod 600 ccing.pem
Then do
$ ssh -i ccing.pem ubuntu@ec2-54-173-153-28.compute-1.amazonaws.com

The team should feel free to change the SSH authentication method, add more users, etc. Perhaps it would be best to designate someone from the team  to be the main admin for the server — but it’s up to you.

### External Ports
Network security settings for the server allow external connections on the usual ports 22 (SSH) and 80 (HTTP) as well as the special ports 9000, 8080, 8000, 2222, and 3000. Hopefully that will be sufficient to accommodate the externally accessible services we’ll run for the project.
### Welcome to the mongodb docker-volumes wiki! We will create the docker volumes and persist the data! Let's see how we can do it

### To install docker on your machine (macOS/Linux/Windows), please visit the official website and follow the instructions - [Docker official website](https://www.docker.com/)

### Create volume 

`docker volume create mongodbdata`

### Create and run mongodb container

`docker run --name mymongodb -p 27018:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=mypassword -v mongodbdata:/data/db -d mongo`

### Execute the bash shell

`docker exec -it mymongodb bash`

### Inside the shell

`-> mongo`

`-> use admin **//switched to db admin**`

`-> db.auth("admin", passwordPrompt()) // **enter the above password - "mypassword"**`

`-> show dbs`

### Create the database

`> use dockervolumemongodb`

### Insert some data to the users collection

`> db.users.insert({"userName": "jaydesai", "password": "thisismypassword"});`

`> db.users.insert({"userName": "johndoe", "password": "thisisjohnspassword"});`

### To verify if the insertion is proper

`db.users.find({})`

### Stop & Remove the docker container 

`docker stop mymongodb && docker rm mymongodb`

### Now, let's re-run the container and verify whether our database exists 

`docker run --name mymongodb -p 27018:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=mypassword -v mongodbdata:/data/db -d mongo`

### Perform the above step, switch to admin user, enter your password and verify if the Database create earlier exists

### See all the databases, and you will find the DB which is created earlier
`show dbs`

### Use dockervolumemongodb
`use dockervolumemongodb`


### Verify collection and data exists

### db.users.find({})


_`{ "_id" : ObjectId("5f816c888d621b5887605b4f"), "userName" : "jaydesai", "password" : "thisismypassword" }`_
_`{ "_id" : ObjectId("5f816c8f8d621b5887605b50"), "userName" : "johndoe", "password" : "thisisjohnspassword" }`_


We have successfully created docker volume and persisted the data..!!

One last thing, You might want to transfer or load the data across different containers...just change the name of your container and load the data from the same volume

`docker run --name mymongodb_new -p 27018:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=mypassword -v mongodbdata:/data/db -d mongo`

You should find the same Db & data within the container.

AND WE'RE DONE! 





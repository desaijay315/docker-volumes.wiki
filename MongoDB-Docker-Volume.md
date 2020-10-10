### Welcome to the docker-volumes wiki!

### create volume 

`docker volume create mongodbdata`

### create and run mongodb container

`docker run --name mymongodb -p 27018:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=mypassword -v mongodbdata:/data/db -d mongo`

### execute the bash shell

`docker exec -it mymongodb bash`

### inside the shell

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




### Welcome to the postgresSQL database docker-volumes wiki! We will create the docker volumes and persist the data! Let's see how we can do it

### Create volume

`docker volume create postgres-data`

### Create and run postgresSQL container

`docker run --name postgresdb -p 5432:5432 -e POSTGRES_PASSWORD=mypassword -e POSTGRES_DB=dockerpostgres -v postgres-data:/var/lib/postgresql/data postgres`

### Execute the bash shell

` docker exec -it postgresdb bash`

Inside the shell

**Connect to the database**

` psql -h localhost -U postgres -W dockerpostgres`

### Create usersdata table 

`create table usersdata(username varchar(50), password varchar(50));`

### Insert some users data

`insert into usersdata (username, password) values ('jaydesai', 'thisismypassword');`
`insert into usersdata (username, password) values ('johndoe', 'thisisjohnspassword');`

### Stop & Remove the docker container

`docker stop postgresdb && docker rm postgresdb`

### Now, let's re-run the container and verify whether our database exists

`docker run --name postgresdb -p 5432:5432 -e POSTGRES_PASSWORD=mypassword -e POSTGRES_DB=dockerpostgres -v postgres-data:/var/lib/postgresql/data postgres`

Connect to the dockerpostgres & see the relations

`usersdata=#  \dt;`

**List of relations**

 Schema |   Name    | Type  |  Owner  
 
--------+-----------+-------+----------

 public | usersdata | table | postgres

(1 row)



`select * from  usersdata;`

 username |      password    
   
----------+---------------------

 jaydesai | thisismypassword

 johndoe  | thisisjohnspassword

(2 rows)

AND WE'RE DONE!

We have successfully created docker volume and persisted the data..!!









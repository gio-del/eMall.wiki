# Installation Guide

## Docker
### Install Docker and Docker compose
Install Docker from [here](https://docs.docker.com/get-docker/)

At the end of the installation verify that everything is ok:
```cmd
docker-compose -v
```
```cmd
docker -v
```
You should see something like this: ![]('link all'immagine di versioning')

### Start the container
Now that you have Docker and Docker compose installed, clone the repo and execute the following commands:
```cmd
cd ITD
docker-compose build
docker-compose up
```

### Prepare the DB

In the log of the docker container when you see 'Database is ready to accept connection' means that the web app is ready.

Navigate to http://localhost:8080/ (adminer home)


Here you will find an authentication page ![link photo adminer auth home page con campi non compilati]


Login selecting 'PostgreSQL' as System, 'postgres' as Server, 'postgres' as Username, 'postgresql' as Password and 'eMall' as Database.
![link photo adminer login page con campi compilati]

Now you are in the Database. Click SQL Command in the left side. 

In the field just paste the content of db_preparation.js that you will find in the folder ITD/db ![photo dell'albero delle cartelle fino a ITD/db]. 

This file is just a merge of reset, dump and populate that will insert in the database some data useful for you to prove the web app.

Click on Execute ![photo dell'sql command pastato]

### Use the App

Navigate to http://127.0.0.1:5173/home and enjoy.

### Registration

- To use the app you need to be authenticated then register an account (Signup) or login (Login). 
- During the Signup phase it will be asked to insert a code sent via SMS. We DO NOT send it via SMS, we use a mock API.
- You can find your code in the DB via http:localhost/8080 (as before) selecting the table cpo_code or driver_code (depending on your chose role) - ![photo database select cpo_code / driver_code]. 
- Or you can find the code in the docker log ![photo sent code to xyz]

### Alternative way (not suggested)
You should install node.js runtime from [here](https://nodejs.org/en/)

After cloning the repo, you can execute ```npm i``` in both server and client folder to download the node_modules required.

Then you should execute ```node index.js``` in the server folder to start the server

In the client folder you should execute ```npm run build``` and then ```node index.cjs```

### Troubleshoot docker-compose
If you see an error like this: ![](link photo error docker)

Need help? Contact one of us via the mail in the README.md

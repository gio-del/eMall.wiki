## Install node.js

You should install node.js runtime from [here](https://nodejs.org/en/). A version of node ^16.17.0 is fine.

## Clone the repo and install dependencies

After cloning the repo, you can execute ```npm i``` in both server and client folder to download the node_modules required (dependencies).

## DB Preparation

Now you need a local instance of postgres. This can be from your local machine or from a postgres docker image.

Change the db.js file in itd/server/db to connect to your postgres instance. In particular change host, user, password and port

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/db_conf_file.png?raw=true)

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/db_conf_pg.png?raw=true)

Now you need to execute some SQL statements in your DBMS. This can be done via SW like phpMyAdmin, Adminer or pgAdmin.

Create a DB 'eMall' or whatever the name you choose in db.js

Executes SQL statements in the itd/db/db_preparation.sql

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/db_preparation_folder.png?raw=true)

Now the DB is ready.

## Starting the server and client

Then you should execute ```node index.js``` in the server folder to start the server. This will make the server accessible at http://localhost:3000 and the api at http://localhost:3000/api

In the client folder you should execute ```npm run build``` and then ```node index.cjs```, this will create a 'dist' folder and serve it at http://localhost:5173

### Use the App

Navigate to http://127.0.0.1:5173/home

### Registration

- To use the app you need to be authenticated then register an account (Signup) or login (Login). 
- During the Signup phase it will be asked to insert a code sent via SMS. We DO NOT send it via SMS, we use a mock API.
- You can find your code in the DB via http:localhost/8080 (as before) selecting the table cpo_code or driver_code (depending on your chose role)
- Or you can find the code in the server log

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/sms_code.png)

***Need help? Contact one of us via the mail in the README.md***

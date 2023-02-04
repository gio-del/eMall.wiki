Jest tests will make us of the DB so there is a little preparation to do.

First, build and start the container as described in the installation guide

## DB Preparation

Go to the db.js files

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/db_conf_file.png?raw=true)

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/db_conf_pg.png?raw=true)

Change host to 'localhost' and port to '5432'

## Run the tests

Open a terminal in the itd/server folder and type ```npm run test```
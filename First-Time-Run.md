# Running The Wall App for the first time:
## Pre-Requisites
In order to run The Wall App, you will need to have:
* docker-compose

## For a successful deployment of The Wall App, in your first run you have to:

1. `$cd thewall-project`
2. Create a file called `varsettings.env` which we will use to tell Docker what ENV variables we need. Format is specified [here](https://github.com/octaI/thewall-project/wiki/varsettings.env-file-format). Be sure to set the DEBUG variable to 'True'.
3. Do `$docker-compose up`. Make sure both containers are up and running using `docker ps` in another terminal. 
4. 

# Running The Wall App for the first time:
## Pre-Requisites
In order to run The Wall App, you will need to have:
* docker-compose

## For a successful deployment of The Wall App, in your first run you have to:

1. `$cd thewall-project`
2. Create a file called `varsettings.env` which we will use to tell Docker what ENV variables we need. Format is specified [here](https://github.com/octaI/thewall-project/wiki/varsettings.env-file-format). Be sure to set the DEBUG variable to 'True'.
3. Do `$docker-compose up`. Make sure both containers are up and running using `docker ps` in another terminal. 
4. Now you need to register the app in the Oauth platform, to enable Token Authentication. Navigate in a browser to `http://localhost:8000/o/applications/`
5. Click on the 'New Application' button
6. Register your application with the following settings:
    
    **Name**: just a name of your choice

    **Client Type**: confidential

   **Authorization Grant Type**: Resource owner password-based
7. Set the respective `CLIENT_ID` and `CLIENT_SECRET` environment variables in `varsettings.env`
8. Gracefully stop the containers with a `SIGINT` (`Ctrl + C`). Set the DEBUG variable to `False` and do step 3 again.
9. That's it!!


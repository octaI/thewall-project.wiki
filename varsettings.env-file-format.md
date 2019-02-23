# Format of varsettings file

The varsettings file enables us to tell `docker-compose` what environment variables are needed in order to make The Wall App work correctly and securely. This file should never be committed to a repository as it contains sensible information about the application.

## File Format

`SECRET_KEY=<SecretKey>`

```
`DEBUG=<Boolean>`


`CLIENT_ID=<ClientId>`

`CLIENT_SECRET=<ClientSecret>`

`SG_APIKEY=<SgApikey>`

```

## Variable Values

`<SecretKey>` must be a 50 character string literal, randomly generated.


`<Boolean>` If set to 'True', django DEBUG mode will be enabled, which is needed to setup the next two values. It should be set to 'True' for your first time run, and afterwards set to False when deploying.

`<ClientSecret>` is the Client Secret obtained when registering The Wall Application on the Oauth platform

`<ClientId>` is the Client ID obtained when registering The Wall Application on the Oauth platform

`<SgApikey>` is the API Key generated on the Sendgrid platform, with the required permissions stated on this wiki.


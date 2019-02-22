# Format of varsettings file

The varsettings file enables us to tell `docker-compose` what environment variables are needed in order to make The Wall App work correctly and securely. This file should never be committed to a repository as it contains sensible information about the application.

## File Format

`SECRET_KEY=<SecretKey>`


`DEBUG=<Boolean>`


`CLIENT_ID=<ClientId>`

`CLIENT_SECRET=<ClientSecret>`

`SG_APIKEY=<SgApikey>`




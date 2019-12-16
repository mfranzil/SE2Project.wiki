# SlackApp - Software Engineering 2 project - UniTN

Repository for the Software Engineering 2 exam project - UniTN.

## The project

Our project is an application that proposes to create a virtual space for [slackliners](https://en.wikipedia.org/wiki/Slacklining) where they can share their slackline position with other members, along with rating and reviewing them on a map.

## Members

* Matteo Franzil (192198) - [@mfranzil](https://github.com/mfranzil/)
* Simone Nascivera (193246) - [@simonenascivera](https://github.com/SimoneNascivera)
* Daniele Parmeggiani (193729) - [@dpdani](https://github.com/dpdani)
* Stefano Facchini (195982) - [@stefano-facchini](https://github.com/stefano-facchini)
* Paolo Baiguera (194008) - [@paolobaigueraunitn](https://github.com/paolobaigueraunitn)

## Heroku link

The API is automatically deployed on **Heroku** via CD once the Travis CI integration tags a build as passed. The app is available [here](https://se2-project.herokuapp.com/api/v1/).

## SwaggerHub link

Documentation for the API is available on **SwaggerHub** [here](https://app.swaggerhub.com/apis-docs/mfranzil/SlackApp/v1).

## Product Backlog

The **product backlog** is available [here](./ProductBacklog).

## Sprint Backlog

The **sprint backlog** is available [here](./SprintBacklog).

## Project Report

The **project report** is available [here](./ProjectReport).

## Configuration

This repo uses [express-starterkit](https://github.com/jorgeramirez/express-starterkit) by [jorgeramirez](jorgeramirez) and thus uses the same configuration as that repository.

## Environment variables

The following enviroment variables are required for operating the API server locally.

* `PORT = 3000` - **Server port number**
* `LOG_LEVEL='debug'` - **Logging level for Winston**
* `PGHOST='...'` - **Hostname for the DB**
* `PGUSER='...'` - **Username for the DB**
* `PGDATABASE='...'` - **Database name for the DB**
* `PGPASSWORD='...'` - **Database password for the DB**
* `PGPORT=...` - **Database port for the DB**
* `ACCESS_TOKEN_SECRET = ...` - **JSON web token**
* `EXPIRATION_TOKEN = 7200` - **JWT expiration, in seconds**
* `VERSION = 1` - **Version prefix**

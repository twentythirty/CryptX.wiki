Welcome to the CryptX wiki!

This should be considered the central _official_ resource for all things CryptX during development.

## At a Glance

CryptX is a system built on top of [Node.js](https://nodejs.org), using [Express.js](https://expressjs.com/) as its main server framework and [PostgreSQL](https://www.postgresql.org) for its RDBMS. 

CryptX is deployed to [Heroku](https://www.heroku.com) with CI/CD enabled and linked to this repository. Every push triggers Heroku to run the associated system tests, written using the [chai](https://github.com/chaijs/chai) property extensions, run via [mocha](https://mochajs.org/). 
***

Quick links:
* To setup your work environment before delving into the CryptX codebase, please refer to the information on the [Getting Started](getting-started) page.
* To get a quick overview of the various organisational aspects of the codebase, look [here](code-overview). 
* For a more detailed description of how the CI/CD process works, please refer to the [CryptX CI](cryptx-ci) page.
* For information on the database migration mechanisms, look [here](db-management).
* For information on tests, please refer to [Testing](testing).

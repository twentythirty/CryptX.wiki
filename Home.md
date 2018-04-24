Welcome to the CryptX wiki!

This should be considered the central _official_ resource for all things CryptX during development.

## At a Glance

CryptX is a system built on top of [Node.js](https://nodejs.org), using [Express.js](https://expressjs.com/) as its main server framework and [PostgreSQL](https://www.postgresql.org) for its RDBMS. 

CryptX is deployed to [Heroku](https://www.heroku.com) with CI enabled, meaning that builds happen automagically every time a commit is pushed to this repository. This also triggers Heroku to run the associated system tests, created by the code authors (written using the [chai](https://github.com/chaijs/chai) property extensions, run via [mocha](https://mochajs.org/)). 
***

Quick links:
* To begin working with the CryptX codebase, please refer to the information on the [Getting Started](getting-started) page.
* For a more detailed description of how the CI/CD process works, please refer to the [CryptX CI](cryptx-ci) page.

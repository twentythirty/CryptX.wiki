## At a Glance

CryptX is a system built on top of [Node.js](https://nodejs.org), using [Express.js](https://expressjs.com/) as its main server framework and [PostgreSQL](https://www.postgresql.org) for its RDBMS. 

CryptX is deployed to [Heroku](https://www.heroku.com) with CI enabled, meaning that builds happen automagically every time a commit is pushed to this repository. This also triggers Heroku to run the associated system tests, created by the code authors (written using the [chai](https://github.com/chaijs/chai) property extensions, run via [mocha](https://mochajs.org/)). 

## To get started:
* Install the Node runtime for your system from https://nodejs.org/en/
* Install the Heroku CLI tools at https://devcenter.heroku.com/articles/heroku-cli
* Clone the code repository to a folder of choice `git clone https://github.com/twentythirty/CryptX.git`
* Got to the cloned folder:
  * Perform the Heroku CLI login steps `heroku login`
  * Run `npm install`

Basic setup should be complete at this point, though issues are always possible
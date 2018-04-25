**Note**: this document assumes you have already prepared a working development environment on your machine to start making changes to CryptX and keep testing them. If you have not done so but would like to, the required information is on the [Getting Started](getting-started) page.

***

### Incremental Changes

When `npm start` is run, the system will invoke the `startup.sh` script located in the project root. This is done because it allows running the system via the [nodemon](https://github.com/remy/nodemon) wrapper in development, instead of just `node` like we do in production.

With the help of `nodemon`, the server restarts every 2.5 seconds of typing inactivity from the developer, allowing for continuous testing of small changes (this parameter is configurable via flag in the script).


## Overview

CryptX stores a number of things in persistent storage. For these cases we use a relational database, PostgresSQL. With the app being deployed on Heroku, this database becomes available via the [Heroku Postgres Addon](https://elements.heroku.com/addons/heroku-postgresql) for the `cryptx-app` apps.

A separate `postgres` instance is configured for production and staging apps, with the `DATABASE_URL` configuration variable pointing to the right ones. 

Within the CryptX Node.js code, interactions with the database are achieved via the [Sequelize](http://docs.sequelizejs.com/) ORM wrapper. Using Sequelize allows code authors to handle things on the level of object states and let the ORM generate and perform all the relevant queries when it comes to persistence.

## Migration

CryptX uses the database-agnostic [umzug](https://github.com/sequelize/umzug) library to perform database migrations. According to the may its configured, (which can be found in the `migrator.js` file in the source root), `umzug` will look for migration files within the `migrations` directory. These files have a specific naming convention - a numeric identifier of basic ordering, a few words to describe the change nad the `.js` file extension. Inside the 2 defined methods show how to add content to the database and how to subsequently remove it (if a migration is being rolled back). CryptX runs a forward migration on startup, so that if any DB changes have been added to the folder, they will get picked up next time you run `npm start`. **Local database recommended.**

In the case of CryptX, [umzug is working with Sequelize (demo)](https://github.com/abelnation/sequelize-migration-hello), so adding database fields and removing existing ones is done using the [queryInterface](http://docs.sequelizejs.com/class/lib/query-interface.js~QueryInterface.html), not pure SQL. Furthermore, the migrations are afforded persistent storage in a special `SequelizeMeta` table that keeps track of applied migrations to make sure it doesn't fire the same one twice. Rule of thumb is to focus more on the `up` migration method as rollbacks are relatively unlikely.

**When adding a migration**: Add a new `.js` file in the `migrations` folder. The name of that file needs to begin with a number that is sequentially larger than all the migrations that came before it. Using a pure Unix timestamp sounds good, but using an actual formatted date instead is much more readable. Follow that date with a few words to describe the migration and finish with the `.js` extension. Create an `up` method following the examples already in the source. Express the desired DB change using the `queryInterface`. If possible, add an appropriate `down` method.
**Note**: this document assumes you have already prepared a working development environment on your machine to start making changes to CryptX and keep testing them. If you have not done so (but would like to), the required information is on the [Getting Started](getting-started) page.

**Note 2**: this document leaves out 2 important parts of the codebase: the `migrations` folder and the `tests` folder located at the sources root. This is because both are relatively complex topics with their own complete pages. To find out more about `tests` look [here](testing). Information on the `migrations` folder is [here](db-migration).

***

## Configuration
The `config.js` file located in the `config` folder is used to slurp the `.env` file provided for system startup, add its own defaults to any missing parameters and create a global `CONFIG` variable available anywhere within the app without any extra imports, apart from the one at the top of the main file, `app.js`.

## Jobs
Schedule-able jobs are located in the `jobs` directory. When a new job is added, some trigger rules will need to be established using [cron-style expressions](https://www.npmjs.com/package/node-schedule#cron-style-scheduling). A `worker` will need to be assigned to the job in Heroku's `Procfile`. This will not scale the running dynos automatically though, so this will require a call to `heroku ps` after deploy.

## Incremental Changes

When `npm start` is run, the system will invoke the `startup.sh` script located in the project root. This is done because it allows running the system via the [nodemon](https://github.com/remy/nodemon) wrapper in development, instead of just `node` like we do in production.

With the help of `nodemon`, the server restarts every 2.5 seconds of typing inactivity from the developer, allowing for continuous testing of small changes (this parameter is configurable via flag in the script).

## Separation of Concerns

The codebase is written with an MVC pattern in mind. 

**Model**

Here the data is described in files within the `models` folder, except for the special file `index.js` which is used to collect the rest into a [Sequelize'd](http://docs.sequelizejs.com/) map of useable mappings. These data files describe persistent state and basic functionality that can be achieved without involving other models or application logic (like transforming a single property or converting the model to a View JSON).

**View**

Views are transfer representations of the model objects described above. These use the JSON format. Views act as input parameters for Controller methods that handle __POST__ requests or as return values for any Controller methods that need to return a value (which is likely all of them). Applying any logic directly to a view after it has been serialized or before it has been deserialized is discouraged. Views are not described in separate code files and can be considered transient.

**Controller**

Controllers are described in files within the `controllers` directory. These are collections of client-facing functions that work with the request and response objects directly. Controllers __should__ be used to deserialize input parameters, passing them to associated services and then serializing the output of those services to pass it back in the response using the correct form.

**Services**

Technically a chunk of the **Model** code in classic MVC. Functions described in files in the `services` folder should contain core application logic, dealing with state changes and business rules. This provides a natural separation of concerns for the actual controllers and models, as those can remain responsible for managing views and describing persistent data, respectively.

## Route Mappings
Routes are described in the versioned files within the `routes` folder. This is where the request paths, when used with specific HTTP verbs, get linked to controller functions that implement them. This is also where all the custom request pre-processors are linked to specific paths, which allows performing custom actions on all requests within those paths before they actually hit the controllers. These are called custom `middleware` and are located in the `middleware` folder.
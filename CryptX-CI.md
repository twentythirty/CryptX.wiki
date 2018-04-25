CryptX is hosted on [Heroku](https://heroku.com). 

If you are logged in, and the permissions are setup correctly, [this](https://dashboard.heroku.com/teams/cryptx/overview) should take you to the CryptX team dashboard.

From here, the `Apps` tab should show 2 _pipelines_, one containing the `production` app and one containing the online test app, a.k.a `staging`.

The staging pipeline, `cryptx-app-staging` is setup in such a way that, with every commit to this repository, this pipeline will trigger a test run and run `npm test` on the committed source (after setting up the node environment for itself). This behaviour is configured via the `app.json` file in the application root directory.

If a test requires certain environment parameters to run, those need to be set separately in the pipeline configuration screen (ex. for the `cryptx-app-staging` pipeline that would be here: https://dashboard.heroku.com/pipelines/e5a77db5-deec-45ce-952f-e428be28834a/settings).

After tests are successfully completed, the Continuous Deployment (CD) phase begins and Heroku builds the app for deployment purposes.

In case of the `production` pipeline `cryptx-app`, the app is built with every successful commit to the `master` branch, but without a test run. As such, direct commits of untested code to `master` are discouraged. To run the tests locally, one would call `npm test` from the root source folder, assuming the `.env` file is correctly setup.





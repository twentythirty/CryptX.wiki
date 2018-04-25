CryptX is hosted on [Heroku](https://heroku.com). 

If you are logged in, and the permissions are setup correctly, [this](https://dashboard.heroku.com/teams/cryptx/overview) should take you to the CryptX team dashboard.

From here, the `Apps` tab should show 2 _pipelines_, one containing the `production` app and one containing the online test app, a.k.a `staging`.

The pipelines are setup in such a way that, with every commit to this repository, these pipelines will trigger a test run and run `npm test` on the committed source (after setting up the node environment for). This behavior is configured via the `app.json` file in the application root directory.

If a test requires certain environment parameters to run, those need to be set separately in the pipeline configuration screen (ex. for the `staging` pipeline that would be here: https://dashboard.heroku.com/pipelines/e5a77db5-deec-45ce-952f-e428be28834a/settings).

After tests are successfully completed, the Continuous Deployment (CD) phase begins and Heroku builds the app for deployment purposes. This happens separately on in parallel for the `production` and the `staging` environments. 





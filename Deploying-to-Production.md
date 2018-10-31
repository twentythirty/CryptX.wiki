Independently of the architecture of CryptX as a system, the actual deployment process is separated into 2 distinct profiles (pipelines).

The profiles are **staging** and **production**. In Heroku these are presented by different _pipelines_, because those allow automating certain aspects of how a specific build is launched.

***
## Deploying to Production

The production Heroku pipeline, titled _cryptx-pipeline_ contains one app, _cryptx-app_ in its PRODUCTION phase. The phase an app is put into determines the sort of default behaviour that will be used by the build pack invoked while performing the actual build. 

The management of the production pipeline is not inherently different from management of the staging pipeline - If CI/CD is enabled it can run tests on branch deploys and it can use global variables specified under the `Settings` tab to run those tests with.


For the sake of predictability, CI/CD features are currently **disabled** on the prod pipeline (and should probably stay that way, if you let Heroku take control of this part it starts getting _ideas_). To manually deploy a branch into the production app, Use one of 2 routes:

* On the main pipeline screen, with the 3 app phases displayed, rightmost phase (PRODUCTION) containing the app _cryptx-app_, click on the inside of the two-way dropdown button in the upper-right corner of the app card. This should popup a submenu that lets you select the option to `Deploy a branch...`. 
* On the main pipeline screen, with the 3 app phases displayed, rightmost phase (PRODUCTION) containing the app _cryptx-app_, click on the name of the app in its card. This will take you to the tabbed single-app page. Here you can navigate to the `Deploy` tab and at the bottom there is a `Manual deploy` section.

Either way, pick the branch you wish to deploy (it doesn't have to be the `master` branch, regardless of the app phase) and press the corresponding button. 

`WARNING: This build command bypasses tests, they are only launched as part of an enabled CI/CD process.`

The difference in picking the deploy method is where you will see the build status:
* if you deploy from the pipeline view, the build status hotlink will appear at the bottom of the app card in its phase
* if you deploy from the app `Deploy` tab, the build status will only be visible on the `Activity` tab of that app screen.

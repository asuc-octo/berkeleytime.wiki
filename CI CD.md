# Continuous Integration/Continuous Deployment


## How to Deploy

The deployment process is different for development, staging, and production environments.

### Development

1. Go to the [actions page](https://github.com/asuc-octo/berkeleytime/actions).
2. Ensure "Deploy to Development" is the selected action on the left sidebar. Alternatively, go to this [link](https://github.com/asuc-octo/berkeleytime/actions/workflows/cd-dev.yaml).
<!-- The link above depends on the name of the action file (currently cd-dev.yaml). -->
3. Click on "Run workflow", selecting your branch and inputting a time to live in hours. Please keep this value a reasonable number.
4. Once the action starts running, click into the action and watch the status of each step. If the deployment fails, the action will fail as well.
5. After the action succeeds, go to `www.abcdefg.stanfurdtime.com`, where `abcdefg` is the first 7 characters of the latest commit's hash. This is also shown on the summary tab of an action workflow.

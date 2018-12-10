Environments are the sites, where the deployment of the codebase runs on. Based on the configuration of the environment, the app can display different behaviour. In our process we define four different environments:
- `development`: the local development environment of each developer. It is located on the personal desktop of each developer and it is where the app runs, while it is being developed.
- `testing`: the testing environment usually lives inside the CI system. It is a temporary environment created each time the continuous integration process is triggered and it is used for [[testing purposes|Testing]] (API testing, User Acceptance Testing etc.)
- `staging`: the staging environment must be identical to the production environment. It is used for testing the app in an environment as close as possible to the production environment, before releasing the next version of the app. The `developer` branch is pushed there when using a continuous delivery system, after passing the continuous integration testing phase. The staging environment can be used also by the PO or the QA for manually testing the app. Also it can be used for the final testing of any database migrations that need to take place. Last but not least it can be use to showcase the customer your progress and receive feedback.
- `production`: the production environment is where the production release of the app runs. It is where app the real users see, runs.

Environments are also used for implementing the 3rd factor of a twelve factor app: [Config](https://12factor.net/config). This factor defines that what should vary between deploys is the configuration and not the code. **The twelve-factor app stores config in environment variables (often shortened to env vars or env).** Env vars are easy to change, cannot be accidentally committed to the repo like config files and are OS agnostic. Some example are:
- `NODE_ENV=testing`
- `MONGO_URI=mongodb://username:password@example.com:27017/agiledevops`
- `API_KEY=abcdefghijklmnokqrstuvwxyz`

**To test that your app is configured correctly:** _If your codebase is released in public, will any credentials be compromised?_

Finally, a personal preference is to make the app crash if an env var is not set up correctly into the running environment, instead of assigning a default value. For example:

**Do this**

    process.env.NODE_ENV || throwErr('NODE_ENV is unset')

**Don't do that**

    process.env.NODE_ENV || 'development'

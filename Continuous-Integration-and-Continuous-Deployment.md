What they are for and what tools to use.

# Continuous Integration

When the team commits work it is nice to confirm immediately that the code committed works as expected. You also need to to avoid discussion like:

> it works on my machine

Potential issues that works on your machine but not on others are:

- Forgot to commit a new file
- Forgot to save a dependency on package.json
- Doesn't work crossplatform
- Node version conflicts
- Bad merge
- Not running tests

The CI server will:
- run an automated build
- run the tests
- check code coverage
- automate deployment using a continuous deployment service

For open source projects, some free hosted CI solutions are Travis (for Linux/Mac) and Appveyor (for windows)

# Monitoring

- TrackJS
- Sentry
- New Relic
- Raygun

# Continuous Deployment

Deploy separetaelly the API from the UI through the use of cors in the API.
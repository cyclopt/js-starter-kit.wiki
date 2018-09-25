This example applications serves also as a starting kit for future projects.

The app is necessary because many people learn by example.

# Project structure:

- JS belongs in a .js file
- Configuration Object Pattern: Avoid generating JavaScript logic, but rather dynamically generate JSON the JavaScript can use.
- Consider organizing by feature instead of by file type.
- Extract logic to POJO, Plain Old JavaScript Objects

# Tech stack

The demo app will contain the following technologies and libraries:

# Description

The app is simple

# Environments

There are 3 modes you can play with the demo app:

- dev-front: where you play with a mockup server in order to work on the front-end. This
- dev-ful: where you create both the front-end and the back-end
- prod-front: where you 
- prod-full: for deployment using the express app

Why a mock API:
- start development before the API exists
- Independence from the API team (even though it must be in sync)
- Ultra fast
- Test slowleness
- Aids testing

If you are a solo developer then perhaps the mock API doesn't make too much sense, except perhaps that it aids testing in the front-end. json-server comes with CORS as well so you can play straight ahead.




Add here stuff about automated testing:

- **Unit testing**: Unit testing in JS focuses on testing a single function or module. Given a set of parameters the function should return an expected value. They also mock-up external dependencies like API requests, database calls or filesystem interactions.
- **Integration testing**: Integration testing, tests interactions between modules. Could be API tests or UI tests. Both of those test multiple modules in a single test case scenario.
- **API testing**: API testing tests automatically interactions (requests/responses) with the API.
- **User Acceptance testing**: User acceptance or UI testing, tests automatically interactions with the UI.
- **Front-end/Back-end testing**: Usually with front-end testing we mean UI testing and with back-end testing we mean API testing.
- **Regression testing**: Regression testing is running all the tests that exist and not only some recent ones we've built for a code we are building recently.
- **Stress/Limit testing**: Stress and limit testing are tests that use extreme parameters in unit testing or extreme behaviours in UI testing and check if the system handles them appropriately.
- **Coverage**: Coverage indicates the percentage of lines of code, branches or files that were checked by a test.

Because the JS language doesn't provide an opinionated framework for testing and there are numerous packages out there for any kind of testing, we will make our opinionated choices ourselves. The decisions we have to make are:
- Testing framework
- Assertion library
- Helper libraries
- Where to run tests
- Where to place tests
- When to run your tests

## Testing framework

- Mocha
- Jasmine (includes an assertion library)
- Tape
- QUnit
- AVA
- Jest (built over Jasmine)

For the testing frameworks we will choose Mocha for back-end testing and Jest for front-end testing. The developer can later decide which one to choose if he or she wishes to go with one of them.

## Assertion library

- Chai
- should.js
- expect

Jasmine and Jest come with an assertion library. For Mocha we would use chai.

## Helper library

- JSDOM: for running tests on HTML on node without opening a browser
- cheerio: is like jQuery but for the server
- superagent and supertest: can be used for API testing your back-end

## Where to run the tests:

- On the browser with Karma or Testem
- Headless browser with PhantomJS
- In-memory DOM with JSDOM

## Where do I put the tests:

- Centralized
- Alongside the source files

We would choose alongside for: easy imports, clear visibility, convenient to open, no recreating folder structure to store the tests in a centralized folder and finally easier when refactoring and moving files.

The naming for the test fils will be `*.test.js`.

## When should the test run:

> Unit tests should run every time you hit save

Offers rapid feedback, serves as a Test Driven Development approach, offers low friction and increases the visibility of the test.

## Mocking HTTP calls

In order to mock HTTP calls you can use:
- nock
- A static JSON file
- Create a development webserver with for example json-server

You can use schema-faker for creating dummy data.

In our case we will use:
- Declare the schema with json-schema-faker
- Generate random data
- Server via json-server


# Testing the front-end

In React testing is easier. React produces HTML based on props and state.

For testing we will use mocha and expect as a testing framework and Enzyme (uses cheerio, jsdom and react test utils behind the scenes) as a Helper library. Of course there are alternative like: jest, React Test Utils, chai, jasmine etc.

Where to test:
- in the browser (i.e. Karma)
- headless browser (i.e. PhantomJS, Puppeteer form Chrome/Chromium)
- **In-memory DOM** (i.e. jsdom and for examp[le with Enzyme)

We will place the tests in the same path along with the file.

What to test:
- presentation components
- connected components
- redux
  - actions
  - reducers
  - mapStateToProps functions
  - thunks
  - integration test for the store

Testing thunks is more difficult, we need to mock the store (with `redux-mock-store`) and http calls (with `nock`).




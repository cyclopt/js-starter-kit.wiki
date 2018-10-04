Tests are important. Period. Software without tests is considered legacy software [1] (which needs to be renewed with what else? Software with tests).

# Types of tests.

- **Unit Tests**: Unit testing in JS focuses on testing a single function or module. Given a set of parameters the function should return an expected value. They also mock-up external dependencies like API requests, database calls or filesystem interactions.
- **Integration Tests**: Integration testing, tests interactions between modules. Could be API tests or UI tests. Both of those test multiple modules in a single test case scenario.
- **API Tests**: API testing tests automatically interactions (requests/responses) with the API.
- **User Acceptance Tests**: User acceptance or UI testing, tests automatically interactions with the UI.
- **Front-end/Back-end Tests**: Usually with front-end testing we mean UI testing and with back-end testing we mean API testing.
- **Regression Tests**: Regression testing is running all the tests that exist and not only some recent ones we've built for a code we are building recently.
- **Stress/Limit Tests**: Stress and limit testing are tests that use extreme parameters in unit testing or extreme behaviours in UI testing and check if the system handles them appropriately.
- **Coverage**: Coverage indicates the percentage of lines of code, branches or files that were checked by a test.

Because the JS language doesn't provide an opinionated framework for testing and there are numerous packages out there for any kind of testing, we will make our opinionated choices ourselves. The decisions we have to make are:

- Testing framework
- Assertion library
- Helper libraries
- Where to run tests
- Where to place tests
- When to run your tests

## Testing framework

Some testing frameworks in JS are:
- Mocha
- Jasmine (includes an assertion library)
- Tape
- QUnit
- AVA
- Jest (built over Jasmine)

For the testing frameworks we will choose jest for both back-end and front-end testing. The developer can later decide which one to choose if he or she wishes to go ahead with another one.

## Assertion library

Some assertion libraries in JS are:
- Chai
- should.js
- expect

Jest comes with an assertion library. For Mocha one could use chai.

## Helper library

Some helper libraries used in testing:
- JSDOM: for running tests on HTML on node without opening a browser
- cheerio: is like jQuery but for the server
- superagent and supertest: can be used for API testing your back-end

## Where to run the tests:

One can run the tests:
- On the browser with Karma or Testem
- Headless browser with PhantomJS or puppeteer (a headless Chrome browser)
- In-memory DOM with JSDOM

For UI tests we will use JSDOM and for User Acceptance Tests we will use puppeteer.

## Where do I put the tests:

The two options are:
- Centralized
- Alongside the source files

We would choose alongside for: 
- easy imports, 
- clear visibility, 
- convenient to open alongside the code file, 
- no recreating folder structure to store the tests in a centralized folder and finally 
- easier when refactoring and moving files.

The naming for the test files will be `*.test.js`.

## When should the test run:

> Unit tests should run every time you hit save

This option offers rapid feedback, serves as a Test Driven Development approach, offers low friction and increases the visibility of the test.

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

For testing we will use jest as a testing framework and Enzyme (uses cheerio, jsdom and react test utils behind the scenes) as a Helper library. Of course there are alternative like: Mocha and expect, React Test Utils, chai, jasmine etc.

Where to test:
- in the browser (i.e. Karma)
- headless browser (i.e. PhantomJS, Puppeteer form Chrome/Chromium)
- **In-memory DOM** (i.e. jsdom and for examp[le with Enzyme)

We will place the tests in the same path along with the file.

What we will test? Well everything:
- presentation components
- connected components
- redux stuff:
  - actions
  - reducers
  - mapStateToProps functions
  - thunks
  - integration test for the store

Testing thunks is more difficult, since we need to mock the store (with `redux-mock-store`) and http calls (with `nock`).

# Summary

To wrap up the technologies of our testing stack are:

- Jest - basic testing framework

 - ως βασικό testing framework της γλώσσας JS, στην οποία βασίζεται η τεχνολογική μας στοίβα.
- enzyme - ως βασικό front-end testing βοήθημα για την πλατφόρμα React
- supertest  – ως βασική βιβλιοθήκη για API testing σε node.js εφαρμογές
- puppeteer  – για προσομοίωση πλοηγού Chrome για τα UAT
- nock  – mocks για http requests
- jssa  – εργαλείο ανοικτού κώδικα για αναλύσεις στατικού τύπου της γλώσσας JS που περιέχει τις βιβλιοθήκες:
  - eslint  – για  linting στη γλώσσα JavaScript
  - jsinspect  – για την αναγνώριση κλώνων στον κώδικα
  - npm audit  – για την αναγνώριση ευπαθών πακέτων λογισμικού
  - sonarjs  – για ευριστικούς κανόνες ποιότητας κώδικα
  - escomplex  – για υπολογισμό μετρικών πολυπλοκότητας κώδικα
- npm-scripts  – για την αυτοματοποίηση διαφόρων εργασιών των προγραμματιστών
- CircleCI  – εφαρμογή για Continuous Integration/Continuous Deployment
- artillery  – για έλεγχο επιδόσεων
- husky  – για την υλοποίηση hooks προγραμματιστικά (για παράδειγμα pre-commit hook)
- cyclopt  – ποιότητα λογισμικού ως υπηρεσία
- Nagios  – εφαρμογή για παρακολούθηση της διαθεσιμότητας των συστημάτων


# References

[1] M.C. Feathers, Working Effectively with Legacy Code, Prentice Hall, 2005. 



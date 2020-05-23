All the source code is stored in this repo. You can clone this repo `git@github.com:Jakky27/UW-Plant-Map.git` locally to test the code. For security reasons, we do not push our database's information to the repo. You can however use your own SQL database when testing.

## Reporting a bug

Before reporting a bug:
- Figure out the steps to reproduce a bug. If you can’t reproduce a bug, there's probably no use in reporting it, unless you provide unique information about its occurrence.
- Make sure your software is up to date.
- Try reinstall the app again to see whether the bug still exists.

What is expected to be in a good bug report:
- A clear summary: A good summary should quickly and uniquely identify a bug report. It should explain the problem, not your suggested solution. Fill in a sentence of about 10 words to describe the bug.
- What errors did you see? What problem do you meet?
- Clear reproducing steps. Describes whether you can reproduce the bug, what method you used to interact with our app, what’s the actual results and your expected results.
- Additional information:
  - Version of Android you are using.
  - Any alternative solutions you have tried so far.

## Structure of the project

There are separate directories for frontend and backend. The app's code is located in the `frontend/` directory, and the server hosted on Heroku is located in the `backend/` directory. 

For the frontend our code is organized using the standard Android project file layout. Our Kotlin code is divided up into a couple key packages:

- `ui`: Classes responsible for dictating the behavior of the android application
- `models`: Data structures for our model
- `clients`: Classes responsible for communication with the backend 

For the backend, the code is firstly divided into a source code folder and a testing folder. 

In the source code folder, `Application.java` contains the entry point that starts backend server. This is where the database connection and the API route mapping is made.

The `models` folder stores model classes. The major classes we have used are Plant and Submission. The folder also stores the data access objects (DAOs) for these two classes. You can make other DAOs for other database models by implementing their interface.

The `controllers` folder stores the HTTP handlers. We use the Spark framework to handle the HTTP requests and responses. 

## Running tests locally

Tests are automatically run on our C/I when a commit is made to master, and you can see them [there](https://app.circleci.com/pipelines/github/Jakky27/UW-Plant-Map). If you would like to run all the tests locally you can use `./gradlew :backend:test :frontent:app:testDebugUnitTest`. The backend test report is in `backend/build/reports/tests/test`, and the frontend test report is in `frontend/app/build/reports/tests/testDebugUnitTest`.

Note that for the frontend we also use manual testing to check that app use cases are met. You can find out more about our manual testing in the `docs/testing/ManualTesting.md` file.

## Adding new unit tests

This project uses JUnit for testing. For the backend, please add the new test code to `backend/src/test/java/edu/uw/cs403/plantmap/backend/<TestTarget>.java`. For the frontend, unit tests can be added to `frontend/app/src/test/java/edu/uw/cs403/plantmap/<TestTarget>.java`. Additionally, Android instrumented tests can be added to `frontend/app/src/androidTest/java/edu/uw/cs403/plantmap/<TestTarget>.java`. Make sure to add whatever package is being tested if it does not already exist there. The naming pattern for the testing class should be 'Test<Name-of-class-being-tested>.java'. Try to use existing frameworks being used in our testing suite (for example, our front end uses Mockito for mocking).
  
## Releasing a new version

To tag a commit for release, go to the Releases tab of our GitHub repo and select 'Draft a new release.' From there use `v<major>.<minor>` as the tag version and `Release <major>.<minor>` as the release title. You will also need to upload the commit's generated APK file from the frontend workflow artifacts, and all the JAR files from the backend workflow artifacts, both of which can be obtained for the current commit on out C/I. Make sure to describe all the new features and known bugs in the release description.

## Coding guidelines

In our project we use Google's style guidelines for [Kotlin](https://developer.android.com/kotlin/style-guide) and [Java](https://google.github.io/styleguide/javaguide.html). Make sure to abide by them.
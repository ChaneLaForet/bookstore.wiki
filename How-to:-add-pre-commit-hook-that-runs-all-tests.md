1. Go to [project root]/.git/hooks
2. Open ```pre-commit.sample``` and replace its contents with the following:
```sh
#!/bin/bash

# run the tests with the gradle wrapper
./gradlew test

# store the last exit code in a variable
RESULT=$?

# return the './gradlew test' exit code
exit $RESULT
```
3. Rename the ```pre-commit.sample``` file to ```pre-commit```.

Result:
Every time you commit some work, the project tests will be run. If the tests fail, you will not be able to commit changes.


Example with failing test:
```sh
julie@DESKTOP-BE4E31Q MINGW64 /c/labs/mprog/bookstore (feature/books)
$ git commit -m "some commit"

> Task :test FAILED

BookRepositoryTest > failingTest() FAILED
    org.opentest4j.AssertionFailedError at BookRepositoryTest.java:126

8 tests completed, 1 failed

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':test'.
> There were failing tests. See the report at: file:///C:/labs/mprog/bookstore/build/reports/tests/test/index.html

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 2s
3 actionable tasks: 2 executed, 1 up-to-date
```

Example with passing test:
```sh
julie@DESKTOP-BE4E31Q MINGW64 /c/labs/mprog/bookstore (feature/books)
$ git commit -m "some commit"

BUILD SUCCESSFUL in 2s
3 actionable tasks: 2 executed, 1 up-to-date
On branch feature/books
Your branch is ahead of 'origin/feature/books' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```
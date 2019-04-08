# 2019-04-05 - 2019-04-07

Attempted unsuccessfully to debug issue #74. Lane would eventually find a solution by replacing the `FragmentPagerAdapter` with a `FragmentStatePagerAdapter`. I am not convinced this should be necessary and it may indicate either a bug elsewhere in our code or a bug in the `FragmentPagerAdapter` itself.

Resolved build/git/CI related issues with merging Ford's calculator branch.

# 2019-03-03

Closed issues 49, 60, 66, and 30.

Complaint: Still have not found an effective way to run UI testing on an automated basis. That is the main contribution 

Commendation: Lane is doing well with the CI pipeline. TravisCI records show that on at least one occasion he reverted changes after CI indicated the changes broke the build, and he appears to be committing code more frequently and in smaller chunks. He is also the second greatest contributor in terms of changes made.

# 2019-02-28

Migrated to `androidx` to make use of the unit testing libraries it provides.

# 2019-02-19

Doing nothing today as I have worked roughly 36 hours on this project since this time one week ago and have work to do for other classes. May update later if I develop some free time.

# 2019-02-18

Wrote [Wiki page](https://github.com/SCCapstone/DBK/wiki/Background-and-Async) on my findings on background tasks and how to unit test them.

# 2019-02-17

There are at this point enough unit tests in place that I can turn off the required merge approval in favor of build badges and frequent commits to master, respecting the principles of Continuous Integration. Most of today has been spent writing unit tests and solving bugs.

As another complaint about the standard library for Android, the documentation on how to test `LiveData` is very poor, but today I found [some unit test's in Google's own source code](https://android.googlesource.com/platform/frameworks/support/+/androidx-master-dev/room/integration-tests/testapp/src/androidTest/java/androidx/room/integration/testapp/test) that test `LiveData` and learned how to better test it in our application.

I did not get to yesterday's stated goal of beginning to work on Bluetooth. A more pressing goal is to finish making the tabs work, which will be the next thing I work on.

# 2019-02-16

Today and yesterday were both spent working on the Beta UI redesign. Today that has finally been "completed", although it is not totally free of even very obvious bugs. Nevertheless, all tests pass so it was merged. Several issues were added for the new bugs it created, which do not yet have tests, and a pull request has been created to merge these changes. It is pending approval from a reviewer within the group before it can be merged to master.

While I waited for that, I did some general housekeeping throughout the repository, including deleting old branches whose changes are either irrelevant or merged with master as well as creating several new issues, categorizing those issues, and adding them to milestones. I also turned off the requirement that unit tests pass in order to merge to master, so that new unit tests can be added without necessarily adding a fix in the same commit. This is to encourage more frequent commits and stronger testing of bugs.

My goal for tomorrow is to create unit test sub-issues for all of the testable bugs we are currently encountering, and then begin working on the Bluetooth `ViewModel` (Issue #50).

# 2019-02-14

Detected and fixed bug where the calculated features of `SiteInfo` were incorrect after it had been stored and retrieved from the database. A unit test was written and this was fixed.

Using `Robolectric`, I was able to avoid making every test involving the database an instrumented test. It is now possible to run all tests on the host machine directly without needing an android device or an emulator. However, I would like to complain about the Android application architecture that creating a database instance requires an instance of the whole operating system (or a simulation thereof) as a dependency rather than directly asking for an SQLite implementation; this is a Law of Demeter violation and makes testing unnecessarily difficult. Further, the `Context` variable is an example of global mutable state (i.e., global variables with extra steps) which is widely agreed to be a bad design pattern.

I have come to accept that Android relies heavily on global variables for the application and interface logic, so I will be trying my best to isolate this from the business logic.

For the time being, the bluetooth code has been commented out. Hopefully working with the asynchronous tasks for the database will provide some enlightenment on how best to handle that.

All issues blocking the UI redesign have been resolved; tomorrow I plan on doing that.

# 2019-02-13

Met with client today. He approves of all of the changes proposed by Dr. Vidal (namely managing several jobs and organizing them, beyond the scope of his original request).

# 2019-02-12

Added several issues to the GitHub regarding the path to our Beta release. Namely, we need to clean up the codebase by feeding everything through the Database to make things better fit the established "best practices".

Among those issues, most of the objects were added to the database, but the view fragments have not yet been changed to reflect this as they need to be redesigned. A redesign has been started, but was abandoned unnecessary work would have been done if the database-related issues were not completed first.

# 2019-02-07

Set up TravisCI to automatically run continuous integration testing, ensure that there are no breaking changes between builds.

# Undated previous logs

The client has stated they want both android and iOS applications.

There are two ways to develop an application for both platforms. ReactNative allows you to write a single code base that can be compiled to both systems, or one can simply use the standard toolkits for both systems. Most of our group does not have JavaScript/ReactJS/JSX programming experience, so in either case we would have to learn a new language.

I've proposed that we learn Swift to write the iOS application, and all of our members already know Java for the Android application.

---------

I've begun setting up the github repository. I added all of the milestones for first semester, a README, and I am beginning to set up TravisCI/CodeCov/CodeClimate/etc. for style enforcement and automated unit testing.

----------

Received documentation from client, but it does not contain any information on bluetooth connectivity.

That is to say, this is not the documentation we requested.

Client is able to meet over the phone today, Wednesday.

---------

# Phone Meeting with Client

## Questions to ask

- What should the bluetooth connectivity accomplish?
- The documentation in the last email didn't mention bluetooh; do you have any additional documentation specific to bluetooth?
- The last email didn't include the pictures of the competitor applications. Do you want our application to mirror those?
- When/how are we going to meet in person?

Pending bluetooth question: we will eventually need a machine to use when writing the bluetooth module.


## Call notes

Meeting Next Wednesday at 1400 to discuss the bluetooth connectivity, receive
hardware, and go over detailed UI design (not exhaustive list)

Client is going to send over documentation that better-matches our needs and a list of competitor applications

-------------------

# In-person meeting with client

Meeting with client today. He has brought a piece of the DBK Drymatic Boost hardware.

App targets a professional who would be using this software (contractors, restoration professionals).

Excel sheet is in email.

## Features

- Psychrometric Calculator (see reets drying academy)
- Bluetooth monitors the status of the machine.

## Bluetooth

- Data can be pulled all at once. Machine saves data until reset.
- Machine will be reset between jobs. No need to filter information.

- Expecting a template from client regarding the format of the excel file that the app should generate.
- Little to no information available regarding bluetooth operation.

### Questions

- What are the units of the quantities? Sample data available (see Github wiki)

- What are the failure modes of bluetooth? Answer: this is totally undocumented.

## Calculators

- All inputs are manual
- Expecting update on energy calculator from client with clarification
- Outputs should be in both US and metric units (possibly configurable in settings)

# Other news

Have attempted to start building application. I can't make it build. Something about Gradle failing to sync.

Github has accepted my application for their student package, so we will be able to have automated unit testing for our code.
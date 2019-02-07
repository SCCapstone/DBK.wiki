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
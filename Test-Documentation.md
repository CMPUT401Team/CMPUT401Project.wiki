#Frontend Tests
The frontend tests were developed using Nightwatch. 
The tests can be found in /classification-workflow-builder/app/tests/. They can be run by specifying in terminal from Classification Workflow Builder directory: 
`./node_modules/.bin/nightwatch path/to/tests/directory` to run the whole directory or 
`./node_modules/.bin/nightwatch path/to/tests.js` to run a single file

##testTagging.js
###Related User Stories:
A User Is Shown A Random Picture of an Animal from the Database for Identification
Once One Animal is Identified Another Identification Will Appear
User Can Submit Their Animal Identification
Parse Animal Database for Possible Identifications
A User Can Change Their Mind and Delete Their Selected Tags
A User When Logging in the First Time is Shown a Tutorial
A User Can Skip an Identification if No Animal is Present
As a Novice User I can be shown a tutorial so I can learn the system

Run using: `./node_modules/.bin/nightwatch app/tests`

#Backend Tests
The backend tests were developed using Play’s testing framework. You must have activator installed and be able to run the camtraps project. See here for deatails: https://playframework.com/documentation/2.3.x/Installing. These tests are in the camtraps repository under camtraps/tests/. 
camtraps/tests/ImageApiSpec.scala 
camtraps/tests/SpeciesApiTest.scala 
camtraps/tests/CrowdSourceTagSpec.scala 

To run the tests, navigate to the camtraps folder and run: `activator test`

This will run all tests.

###Related User Stories:
A User Is Shown A Random Picture of an Animal from the Database for Identification
Once One Animal is Identified Another Identification Will Appear
User Can Submit Their Animal Identification
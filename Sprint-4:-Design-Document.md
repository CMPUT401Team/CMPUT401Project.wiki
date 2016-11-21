# Crowdsourced Species Identification for Camera Traps
## Team Roles
Lexie Bartlett:
- Front-end implementation


Wyatt Fleming:
- Back-end Implementation
- Database changes


Alex Makepeace:
- Project Management
- Front-End Implementation
- UI Design


Sarah Morris:
- Back-end Implementation
- Database changes


Leah Olexson:
- UI Design
- Front-end Implementation


Megan Sumner
- Integration of front and back end
- Back-end too


## Project Plan
## Sprint 3
### Scala API that Grabs Database Query
Expected Completion Date: October 26

We need to build an API that will allow our front end to talk to the back end. This API will create a specific query structure for the 

Dependent On:
Pre Existing Implementations

### A User Is Shown A Random Picture of an Animal from the Database for Identification
Expected Completion Date: November 4


A user, for each animal identification, will be given a photo that is related to the animal that they are trying to identify. This photo is taken directly from the ABMI database at random.

## Sprint 4
###Parse Animal Database for Possible Identifications
Expected Completion Date: November 20

The list of available species to use for identification is populated by the database.

Dependent On:
Pre-existing Implementations

### Once One Animal is Identified Another Identification Will Appear
Expected Completion Date: November 20


Once the user identifies one animal, the next set of photos to identify will appear. This will allow the user to infinitely complete animal identification. An identification will be saved to the user’s account so they can come back to it later.


Dependent On:
User Can Submit Their Animal Identification

### Grab Photo From Database Based on Animal Species
Expected Completion Date: November 23


We need to be able to grab a specific photograph from the database upon request. The request in this case must specifically based upon the type of animal we are looking for. It is related to animals 


Dependent On:
Pre Existing Implementations


## Sprint 5
### User Can Submit Their Animal Identification
Expected Completion Date: November 23


When a user is certain of their identification they can submit it to the database.
Dependent On:
Pre Existing Implementations

### An Expert User Can Identify Animals By Text
Expected Completion Date: November 27


Expert users will have the option to identify the animal that they are examining by text entry. That text entry can be the common name or the latin name of the animal in question. Text Identification is a separate tab that is the expert users first option when a new identification set is given to them.


Dependent On:
Create a Novice User
Create an Expert User

### Grab Photo From Database Based on Animal Species
Expected Completion Date: November 27


We need to be able to grab a specific photograph from the database upon request. The request in this case must specifically based upon the type of animal we are looking for.


Dependent On:
Pre Existing Implementations

### A User Is Shown Three Consecutive Picture of the Same Animal
Expected Completion Date: November 27


A user, for each animal identification, will be given a sequence of three photos that are related to the animal that they are trying to identify. These photos will be a slice of time from when the camera trap was first triggered by the animal forward. They can be differing picture qualities and distance from the camera. The user can move backwards and forwards through the series of photos at will, and be able to skip between them.


Dependent On:
Pre Existing Implementation
If Client can finish database migrations in time

## GANTT
[[GANTT|https://docs.google.com/spreadsheets/d/1R-DNHJpXi1cXZwh7dNxAWB_g0wXZau_4rTQCZuzdwkY/edit?usp=sharing]]
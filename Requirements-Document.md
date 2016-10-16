##Contents  
[Project Overview](https://github.com/CMPUT401Team/CMPUT401Project/wiki/Requirements-Document#project_overview)  
[Project Glossary](https://github.com/CMPUT401Team/CMPUT401Project/wiki/Requirements-Document#project_glossary)  
[Storyboard](https://github.com/CMPUT401Team/CMPUT401Project/wiki/Requirements-Document#storyboard)  
[User Stories](https://github.com/CMPUT401Team/CMPUT401Project/wiki/Requirements-Document#user_stories)  
[Technical Resources](https://github.com/CMPUT401Team/CMPUT401Project/wiki/Requirements-Document#technical_resources)  
[Similar Products](https://github.com/CMPUT401Team/CMPUT401Project/wiki/Requirements-Document#similar_products)  
  
<a name="project_overview"></a>
## Project Overview  
The crowdsourced species identification project will improve and expand on an existing website for analysing and tagging the Alberta Biodiversity Monitoring Institute’s camera trap data. This will save the organization time and money by making it easier for specialists to identify and tag animals in their dataset. This will be accomplished by creating a smoother interface to allow species identification to be crowdsourced. The intended users for this project include anybody interested in the biodiversity of Alberta. This site will have opportunities for both novice and expert users to help with the identification of species. To achieve this, Scala will be used to extend the current API of the website and PostgreSQL will be used to store and access the camera trap information. The deployment of this project will be on Linode, and is being supplied by the client.  

<a name="project_glossary"></a>
## Project Glossary  
Definition of any words that may not be familiar to all involved in the project.  
  
**Camera trap (CamTrap)** - a motion activated camera used to take pictures of animals in certain locations  
**Expert user** - an approved user who has lots of experiences tagging images  
**Novice user** - a new user to the system that may need more guidance in tagging images  
**ABMI** - Alberta Biodiversity Monitoring Institute   

<a name="storyboard"></a>
## Storyboard  
Prototype screens of major workflow patterns through the system.  
![storyboard](https://cloud.githubusercontent.com/assets/8978512/18957418/33e76f86-861c-11e6-841e-03ae9deb0a0f.png)  

<a name="user_stories"></a>
## User Stories  

### Administrator  
**_As an administrator I can filter out pictures of people or identifying vehicles_**  
- Try it with a picture with a vehicle 
- Try it with a picture of a person 
- Try it with a blurred distant person 
- Try it with a blurred distant vehicle 
- Try it with multiple people close together 
   
**_As an administrator I can filter out false positives or bad pictures_**   
- Try it with an empty picture 
- Try it with a blurry picture 
  
**_As an administrator I can accept people as experts_**    
- Try adding an expert 
- Try upgrading a novice user to an expert  
  
### Novice User   
**_As a Novice user I can draw boxes around the animals in the pictures so that we can train the program to find the animals_**   
- Try it with a small animal 
- Try it with a large animal (eg. moose) 
- Try it when there is no animal 
- Try it with a blurry distant animal
  
**_As a Novice User I can be shown three consecutive pictures of the same animal so I can identify it better_**   
- Try it with good pictures of animals 
- Try it with a small animal 
- Try it with a big animal 
- Try it with blurry distant pictures
  
**_As a Novice User I can be shown a list of animals the animal looks like_**  
- Try it with all the different animals 
- Try not selecting an animal 
  
**_As a Novice User I can be shown a list of animals I can compare the animal’s body size_**  
- Try it with all the different animals 
- Try not selecting animals
  
**_As a Novice User I can be shown a list of animals I can compare the animal’s coat_**   
- Try it with all the different animals 
- Try not selecting an animal
  
**_As a Novice User I can be shown a tutorial so I can learn the system_**  
- Try doing the tutorial right 
- Try doing the tutorial wrong 
- Try quitting halfway through 
  
**_As a Novice User I can be shown pictures of the animal I think it is to confirm my choice_**   
- Try it with all the different animals
  
**_As a Novice user I can be shown different variations of the animal to choose from (ex. Young, adult male, adult female)_**  
- Try it with all the different animals and all the selections for all the animals
  
**_As a Novice user I can identify the behaviour of the animal from a list of suggestions_**  
- Try all the different animals and all the different behaviours
  
**_As a Novice user I can choose to be shown another picture set after identifying the first one_**  
- Try after completing one 
- Try exiting out and coming back into the system halfway through
  
**_As a Novice User I can sign in as a user_**  
- Try signing in right 
- Try signing in wrong
- Try creating an account
  
**_As a Novice User I can gain experience points and badges_**  
- Try gaining experience points 
- Try getting all the badges
  
**_As a Novice User I can have a user profile_**  
- Try looking at the profile 
- Try viewing the picture from another account
- Try editing the profile
  
**_As a Novice User I can have a profile picture_**  
- Try viewing the picture 
- Try changing the picture 
- Try viewing the picture from another account
  
### Expert User  
**_As an Expert User I have the Novice User Functionality_**   
- Try the Novice User functions as an expert
  
**_As an Expert User I can be given less guidance and have quicker flow through the program_**  
- Try going through faster as an expert
  
<a name="technical_resources"></a>
## Technical Resources  
Play framework - Used in the existing website
- Download, documentation, and tutorials https://www.playframework.com/
- OAuth 1.0 https://www.playframework.com/documentation/2.5.x/ScalaOAuth
  
Scala - Will be used to extend the current APIs of the current website  
- Coursera lesson on functional programming using Scala  https://www.coursera.org/learn/progfun1
- Download page with documentation, tutorials, and other information - http://www.scala-lang.org/documentation/
  
PostgreSQL - Database
- Download, documentation, and tutorials https://www.postgresql.org/  

React - Front end
- Starter kit with what you need to get started, including examples - https://facebook.github.io/react/docs/getting-started.html
  
Linode - Hosting provider for production
- General information - https://www.linode.com/
- We can setup a Cybera server that is the same as the production server for our testing environment
  
Cybera - Hosting provider for test environments
- Tutorial by Diego Serrano - https://eclass.srv.ualberta.ca/pluginfile.php/3054389/mod_resource/content/1/cybera.pdf
  
Wisconsin Zooniverse Project - Front end tool that aids in the categorization of photos
- https://github.com/zooniverse/Wisconsin-Zoo
  
Zooniverse APIs - APIs that already exist in the Zooniverse front-end and may need to be created in the back-end as well 
- http://docs.panoptes.apiary.io/#reference/0/group-panoptes-api-root
  
NodeJS - Used for front end development
- Reference documents, FAQ, and features: https://nodejs.org/en/docs/
  
Bootstrap - Framework used for building responsive web projects
- Getting started guide with examples and other useful resources: http://getbootstrap.com/getting-started/

<a name="similar_products"></a>
## Similar Products:  
Snapshot Wisconsin - This project uses the same open source Zooniverse project that we will be utilizing and uses it to classify photos from various camera traps located in the state of Wisconsin. It will serve as the main source of inspiration and reference and has been mentioned in the project specifications as an example of the ideal end product.
When this document was created there were 47 projects currently using Zooniverse to help with different types of image classification and identification. We may draw on these projects for ideas and reference points throughout the project. 

##Prioritization of the System Features: 

**Priority 1**: Sprint 3/ Implementation of minimum viable prototype 
- Scala API that grabs database query (Expected completion date: Oct.26)

- Tab interface to swap identification method (Expected completion date: Oct.31)

- A user is shown three consecutive pictures of the same animal (Expected completion date: Nov. 4) 

- Once one animal is identified another identification will appear (Expected completion date: Nov.4) 

- User can submit their animal identification (Expected completion date: Nov.4) 

**Priority 2**: Sprint 4/Building on the MVP 

- Account Creation (Expected completion date: Nov.7) 

- Users can sign in (Expected completion date: Nov.14) 

- An expert user can identify animals by text (Expected completion date: Nov.14) 

- Grab photo from database based on animal species (Expected completion date Nov.14)

- Parse animal photo database for possible identifications (Expected completion date Nov.14) 

- Show Picture of a selected animal (Expected completion date: Nov.21)

- Create a Tutorial for First Time Users (Expected completion date: Nov.21)

- A User is given a list of suggested animals based on their photo (Expected completion date: Nov.21) 

- Create a tutorial for novice users (Expected completion date: Nov.21) 

- Create a tutorial for expert users (Expected completion date: Nov.21) 

- Novice Users will have a confirmation of their animal identification appear (Expected completion date: Nov.21)

- Parse animal photo database based on CamTraps geolocation. (Expected completion date: Nov.21) 

**Priority 3**: Sprint 5/ “Wish List” Features **

- A user can draw boxes around animals if they are unable to identify them (Expected completion date: Nov.27) 

- A Novice User will be given a list of suggested animals based on their body size (Expected completion date: Nov.27) 

- A User will be given a list of suggested animals based upon the coat pattern in their photo (Expected completion date: Nov.27) 

- Show different physical variations of an animal (Expected completion date: Nov.27) 

- Show different behavioural variations of an animal (Expected completion date: Nov.27) 

- User gains points and badges (Expected completion date: Nov.27) 

- Users have profile pictures (Expected completion date: Nov.27)

- Administrators can manually filter out photos that don’t contain animals (Expected completion date: Nov.27)

- Administrators can filter out false identifications (Expected completion date: Nov.27) 

- Administrators can promote people to experts (Expected completion date: Nov.27)

** These items are not necessary just things we would like to get done if we finish other parts early.

##Clear Specification of Your MVP (minimum viable prototype):
**Front End:**
We would like to have a basic novice workflow finished. The user should be shown three consecutive pictures of animals and then be able to choose which animal they think it is from a list of species found in alberta. The user should then be shown another three pictures. 

**Back End:**
Scala API that uses the new database to populate our front-end. The API also takes the user’s identification and adds it to the picture’s database entry. 

 
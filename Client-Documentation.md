#User Manual
##Getting to the Animal Tagging Page

1. Open the ABMI homepage by going to the link provided by ABMI or if running the frontend server locally on localhost:6001. 
2. Click the Get Started button. You will be redirected to the animal tagging page.


##Animal Tagging Page
1. Once you have been redirected to the animal tagging page you will be greeted with a tutorial window.
2. You can skip the tutorial by clicking the “x” in the top right corner of the tutorial pop up. Continue clicking “next” and reading the tutorial until you find the “Finish” button. Once you select the “finish” button the tutorial window will disappear and you will be able to start tagging.
3. You will see a large photo in the middle of your screen to the left. That photo is the animal that you will be tagging. In a large box to the right you will see a large number of animal and species names.
4. To begin tagging, examine the photo on the left and determine the type of species it appears to be. Then look at the species list on the right and choose the most appropriate animal that the photo could be. Click on the name of that animal. If the photo does not appear to have any animals in it check the nothing here button and skip to step 6.
5. Once you have selected the animal type from the list on the right, you will select the number of animals in the photo, after that is done you select the identify button. Once that has been clicked you will see your tag appear in the top left corner of the animal photo.
6. Once you see your tag appear you can click the “finish” button below your photo. The “finish” button will transform into the “next image” button. Select the “next image” button to obtain a new image to classify. Repeat steps 3-6.

#Administrators Guide
##Installing the Frontend Locally
Requires Node.js. It's recommended you manage your Node installations with nvm.


npm install installs dependencies.


**Node Version**
**4.6.0**
**NPM version**
**2.15.9**


In app/lib/ of your project, open config.coffee.  In here, set the environment variables for the camtraps api key and the AWS url.


npm start builds and runs the site locally.


If it doesn't run try:
rm -rf ./node_modules && npm install 
to freshen up your dependencies. And read the warnings, they should should tell you if you're using the wrong version of Node or npm or if you're missing any dependencies.




##Running the Frontend Locally
If the frontend has been installed correctly the only thing needed to start the frontend server is to navigate to the /classification-workflow-builder/ folder and enter npm start in terminal.


The frontend requires the camtraps backend to be running and postgresql database to be running.


##Backend Installation and Running it Locally
The backend is a Lightbend Activator with Play framework for Scala project.  You will need to install Lightbend Activator with Play Framework, version 2.3.  


Install a Postgres Database.  Set up a new superuser called camtraps.  Create a new database named abmi, with the camtraps user as the owner.  Create an environment variable named ‘CAMTRAPS_DB_PASSWORD’ and make it equal to the password for the camtraps user.  


To allow the frontend to use the APIs they must have an api key.  Set up an environment variable named ‘CAMTRAPS_API_KEY’ and make this equal to your api key.  


From the root directory of the camtraps project, run activator.  Once activator is running, run the project with ‘run -Dconfig.resource=dev.conf’.  The config file used can be changed based on which mode you would like to run the project in.  


For more complete instructions for how to install and run the backend please see: https://bitbucket.org/abmi-ic/camtraps 


##New APIs In Scala Backend


###Species Information:
This api is used to get all the information about all species that is needed to display the species in the animal menu list in zooniverse.  The species that are returned are any species, in the species table,  that have a tsn_id greater than 0 
	Method: GET
	Headers: API-KEY
	Endpoint: /api/v1/species-info
	Return Values: JSON array
`[ 
{
"id": 180565,
"common-name": "Badger",
"example-images": "unknown",
"description": "unknown"
}, 
{
"id": 180212,
"common-name": "Beaver",
"example-images": "unknown",
"description": "unknown"
}...
]`




###Species Example:
This api returns example photos of a single species defined by the id provided in the request.  These example photos are returned in the form of urls to where they are hosted on Amazon Web Service.  They are returned in the form of an array.
	Method: GET
	Headers: API_KEY
	Endpoint /api/v1/species-examples/:id
	Return Values: JSON array  (example)
`[
  "https://camtraps.s3.amazonaws.com/examples/BlackBear1.jpg",
  "https://camtraps.s3.amazonaws.com/examples/BlackBear2.jpg",
  "https://camtraps.s3.amazonaws.com/examples/BlackBear3.jpg",
  "https://camtraps.s3.amazonaws.com/examples/BlackBear4.jpg",
  "https://camtraps.s3.amazonaws.com/examples/BlackBear5.jpg"
]`


###Random Image:
This endpoint returns a random image from the database. Currently this endpoint returns a list containing one image, but will return a list of related images when the database updates are complete and the concept of related images exists. “id” is the id of the image in the back-end so that it can be identified and sent back to it and “link” is the url to the hosted image.
	Method: GET
	Headers: API_KEY
	Endpoint: /api/v1/randomImage
	Return Values: Json Array (example)


`[
   {
     "id": 1,
     "link":"https://camtraps.s3.amazonaws.com/examples/BlackBear5.jpg"
   }
]`


###Tag Image:

This endpoint is for classifying an image as a certain species.
	Method: POST
	Headers: API_KEY
	Endpoint: /api/v1/crowdSourcedTag
	Return Values: Json indicating success or failure (example)


The post body must contain that following:


`{
  "image-ids":[1,2,3],
  "tag-id":1
}`


Image-ids is an array of image ids from the back-end, and tag-id is the id of the species that the list of images are being classified as.


On success this returns:


`{
   “status”: “OK”,
   “Message”: “Updated images with IDs: 1, 2, 3 with tag 1”
}`


On failure:


`{
   “status”: “KO”,
   “Message”: “Invalid Species or tag ID”
}`



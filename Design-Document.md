## Crowdsourced Species Identification for Camera Traps Design Document  
### Components Model  
This components model shows a high level overview of the system architecture.  Seeing as there is an existing front-end and back-end that are being integrated, many of the components already exist.  Our main job will be requesting data from the front-end to be served by the back-end.  All data will be stored in a postgres database.  
![component model](https://cloud.githubusercontent.com/assets/8978512/18820911/d46138c2-835e-11e6-8f56-86bac7767dd9.jpg)  
More info on API that will need to be included in the architecture can be found at:  
http://docs.panoptes.apiary.io/#reference/0/group-panoptes-api-root  
### Logical Model of System Domain  
![logical model](https://cloud.githubusercontent.com/assets/8978512/18821661/5b9269a0-8365-11e6-8256-7cf7f7cc53ba.png)  
### Core Dynamics Behavior of the System  
![core dynamics 1](https://cloud.githubusercontent.com/assets/8978512/18820916/da763cd0-835e-11e6-88bf-c610e38591c2.jpg)  
![core dynamics 2](https://cloud.githubusercontent.com/assets/8978512/18820919/dfd22306-835e-11e6-9dd3-1f74234a5990.jpg)
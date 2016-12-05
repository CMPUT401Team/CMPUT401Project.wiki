## Crowdsourced Species Identification for Camera Traps Design Document  
### Components Model  
This components model shows a high level overview of the system architecture.  Seeing as there is an existing front-end and back-end that are being integrated, many of the components already exist.  Our main job will be requesting data from the front-end to be served by the back-end.  All data will be stored in a postgres database.  
![component model](https://cloud.githubusercontent.com/assets/5502816/19420066/dc037bf6-93a0-11e6-8ed1-6b45fbbf3034.png)  
More info on API that will need to be included in the architecture can be found at:  
http://docs.panoptes.apiary.io/#reference/0/group-panoptes-api-root  
### Logical Model of System Domain  
![logical model](https://cloud.githubusercontent.com/assets/8978512/18821661/5b9269a0-8365-11e6-8256-7cf7f7cc53ba.png)  
### Core Dynamics Behavior of the System  
![core dynamics 3](https://cloud.githubusercontent.com/assets/8729626/19420675/b2056906-93ad-11e6-8a35-3047fa2f76f7.png)  
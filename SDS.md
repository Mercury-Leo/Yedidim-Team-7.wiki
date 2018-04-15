# SDS - Software Design Specification

## Introduction Document Goals
The following document will describe the software architecture and design of the project. The document will be in depth detail about the classes and basic structure of the application. Said document will give a basic view and understanding the of the application. 

### Main Product Features & Capabilities

### Main Capabilities

|Capability | Description | consequences|
| --------- | ----------- | ----------- |
| Functioning map service | Using googles map API, the app will have a map in which the user can navigate and see information | Without the map the app itself doesnt hold its own
| Mission service | The app will fetch missions from the mission database and show them at the location | The app will not be playable without this service. |
| Map tools   | Tools to be working with the map such as getting your current location, team table and more  | The player wont be able to get any help on the location. |
| Registration  | The player will get a code from the admin and register to a team  | Wont be able to divide the players into groups.   |
| Emergency contact | A button that in case of emergency the players can contact the admins.  | The players wont be able to contact the admins in case of emergency.           |


## Related Documentation
* [Risk Management](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Inception#risk-management)
* [user manual](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/User-Manual)
* [sds](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SDS#sds---software-design-specification)
* [SDS Review Summary](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS-:-review-summary)
## UML Modeling

![UML](https://i.imgur.com/tcjhXVx.png)

### Deployment Diagrams

![deploy](https://i.imgur.com/K58eJqE.png)

### CRC Cards & Class Diagrams

![Card 1](https://i.imgur.com/4JHsCTC.png)

![Card 2](https://i.imgur.com/ETsye8R.png)

![Card 3](https://i.imgur.com/tUWsAz7.png)

### State Diagram

![state](https://i.imgur.com/40Mrpk4.png)

### Persistence

The mission data will be kept on a remote server (Such as firebase) in which all types of missions will be stored.
The mission data will be pulled from the server once and be kept on the app til exit.

The server will hold the following files:
* Team_list - Will be the list of the teams in the game.
* Mission_type - The type of the mission the admin requests. 

### Non-functional Requirements
### Security

User security is handled from the server. Each team gets a special pass from the server which is given to each member.
Each team member count is entered beforehand so no outer players could try and log in.
In case players try and use a fake-GPS application, there is our built in function with machine learning which checks for fake-GPS and in case a player does use it, the app will stop til its deactivated.  

### Initial Test Plan

We will run a number of tests on the application to check a multitude of features.

GPS-functions:
*  In order to check that the GPS functions as intended we will use a fake GPS 3rd party application to test that the GPS functions on mission points.
*  Giving out of bounds coordination's and see that the GPS wont let such inputs.
*  Giving incorrect coordination's and test if Googles API tests for it.

Anti-Fake GPS functions:
* Use a fake GPS app and change location by random intervals and see if we can catch the app.
* Change location by more than 60 meters.

Mission functions:
* Write test plan to solve ~100 missions.
* Same as test 3.2 but for failed missions.

Menu functions: 
* Check if the Team button gets all the data and shows it correctly.
* Press the emergency button and test that it does contact the Admin automatically.
* Check if the adding manual coordination's indeed shows up on the map and is inbound. 
* Press the end navigation button and see that it sends the player to the end mission.
* Press my location button and see that it indeed shows the player its location.  

### Wireframes

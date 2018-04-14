





|              |                                                                         |  
|--------------|-------------------------------------------------------------------------| 
| Name's project:    | [the race of yedidim](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki)                                                     |
| Team's project:    | [Schlomo Cohen](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Team-Page#dirversity) , [Omer Moshe](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Team-Page#dirversity) , [Osher Siman-Tov](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Team-Page#dirversity) , [Ori Ben-Shitrit](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Team-Page#dirversity), [Mercury Finnegan](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Team-Page#dirversity) |
| Attached file:     |  [more documents](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Product)                                                                        |
| Attached link:     |         [Yedidim Site](https://www.yedidim-odt.co.il/)                                       |


## Table of Contents :

### 1. SRS - Software Requirements Specification


-- 1.1 [Prototype & Risk Status](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#srs---software-requirements-specification) 

-- 1.2 [SRS-Review-Summary](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#srs---software-requirements-specification) 


### 2. Introduction

-- 2.1 [Goal](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#introduction)

-- 2.2 [Scope](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#introduction)

-- 2.3 [Glossary](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#introduction)

-- 2.4 [Overview](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#introduction)

### 3. Use cases

-- 3.1 [Actor & Stakeholer Table](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#use-cases)

-- 3.2 [Main Use-case Diagram](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#use-cases)

-- 3.3 [UC1](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#uc1)

-- 3.4 [UC2](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#uc2)

### 4. User Stories
-- 4.1 [US](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#user-stories)
### 5. Other / Non-functional Requirements


-- 5.1 [Environmental Requirements](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#other--non-functional-requirements)

-- 5.2 [Hardware Requirements](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#hardware-requirements)

-- 5.3 [Additional Requirements](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#additional-requirements)

### 6. User Interface Prototype

-- 6.1 [UIS](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#user-interface-prototype)

### 7. Requirements Table 
--7.1 [Requirements Table](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#requirements-table)

### 8. Current Efforts
--8.1 [Team's efforts](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS#current-efforts)

***


## SRS - Software Requirements Specification

### Prototype & Risk Status

-- [Risk](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/Inception#risk-management)

### SRS-Review-Summary
-- [Review Summary](https://github.com/Mercury-Leo/Yedidim-Team-7/wiki/SRS-:-review-summary)


## Introduction

### Goal
Yedidim organization has been working since 1991 for the sake of children and teens in danger. Yedidim is non-profit and works with 3500 volunteers. The organization supports up to 6000 children annually, who will be the users of the application.

We are making an Android based application for Yedidim(More information in SRS External document) . The application will be shared between the operator and the users(The team). The operator will decide the teams number, navigational zone and difficulty. Each team will get a zone to navigate with attached missions, each team will have to solve missions in order to progress. Each team will have a team leader who will be handling answering the questions. 

The application will have two parts, urban navigation and field navigation (More information on the product wiki).

### Scope
The application(For future reference 'app')  will run only on Android devices and will need functioning GPS service.
The app will have an Admin control panel and user log in. 
The panel components as following:

User log in panel, users will enter a 5 digit code which the admins will provide. Admins will have a unique code '99999'.
The next screen will be team registration which will need a team name and start navigation button.

Navigation panel: None-admin users will have a map with all relevant information about the missions and area. Admin users will be able to see the teams locations at all times.  

### Glossary
Admin - The handler who will manage the navigation yet not bet part of it.
Team leader - Will be part of the users yet only them can answer questions.
User - Part of the team and could be a Team leader.


### Overview
The following content will be a more in depth view about the application.

## Use cases




### Actor & Stakeholer Table

| Actor |      Objective      |
|---|-----------------|
| Player | Will get a map from the server and missions based on locations.  |
| Team Leader | Will answer the questions given per mission.|
| Admin    | Will decide which map and questions to give out to each team. |
| Google maps | Will provide maps and location service. |

### Main Use-case Diagram

### During navigation
![Use case 1](https://i.imgur.com/iPYhhlh.png)

### Registration
![Use case 2](https://i.imgur.com/LWQJm6X.png)

### course of Application

![Use case 3](https://i.imgur.com/sYZ8ZQg.png)

### UC1
|      |                        |
| ----- | --------------------- |
| Name | During navigation |
| Main actor | Player |
| Main Objective | Player starts navigating game -> Opens main menu -> Gets current location -> Get to destination.   |
| Scope | Google maps, Player|
| Interest holders | Player - Get its current location, and other location functions. Admin - Get the users locations if needed. |
| Description | The various functions players can use while navigating.  |
| Trigger | Once navigation starts and the main menu is available.  |
| Pre-conditions | A group of players are logged in as a team. |
| Successful completion | Once the players get to the destination.  |

### UC2

|      |                        |
| ----- | --------------------- |
| Name | Registration |
| Main actor | Users |
| Objective | The course of action the users takes to register to the application. |
| Scope | Users, Database |
| Interest holders | Admin - See the that user logged in. User - Register to a team. |
| Description | The actions user takes to register to a team. |
| Trigger | Once the user gets a code from the admin and can register to a team. |
| Pre-conditions | Get team code from admin. |
| Successful completion | When the user finished and get to the main menu. |

### UC3
|      |                        |
| ----- | --------------------- |
| Name | Course of application  |
| Main actor | Player |
| Main Objective | Player starts navigating game -> Opens main menu -> Gets current location -> Get to destination.   |
| Scope | Google maps, Player|
| Interest holders | Player - Get missions and play with the app. Admin - Get the users locations if needed. |
| Description | The various functions players can use while navigating.  |
| Trigger | Once navigation starts and the main menu is available.  |
| Pre-conditions | A group of players are logged in as a team. |
| Successful completion | Once the players get to the destination.  |

## User Stories
| Story | Description |
| ----- | ----------- |
| Log in | As a user i shall need to sign in to the app to participate in the game. As an Admin i need to sign in to start the game and configure it. |
| Navigation start | when the game start ,the head team need to choose the first  destination to go  |
| Navigation | Every team needs to reach the destination assigned to them with the help of the maps and is localisation  |
| Mission | Once the team reaches the destination they will have to complete a mission to progress. |
|Next destination  | When the team have execute they mission , the team head need to choose the next destination  |
|Teams's score |Any time the player can check the score of is team or is rank (of is team ) compare to the others teams  |
|Help option |if the group need help (problem or some one been injure), they can contact the ADMIN in is phone |
| End navigation | Once the timer runs out, every team has to reach the final destination. |


## Other / Non-functional Requirements

### Environmental Requirements

The app will be Android based and will run with Android version 5.0 and up. 

### Hardware Requirements
*  Android OS version 5.0 and up. 
*  GPS service.
*  Internet connection.

### Additional Requirements

We are not aware of any requirements that contradict other requirements, our requirements are clear and focused, and when we become aware of unclear or conflicting requirements, we will take care of them and adjust accordingly.

## User Interface Prototype

The app will start out with a screen which will need a team name and start button.

![prototype](https://i.imgur.com/PV20O5t.jpg)

Once the team is ready and everyone are signed in, you can start the navigation and you'll get a map with all the missions and timers.

![prototype 2](https://i.imgur.com/gLCRKz1.jpg)

The users can open a menu with more options.

![prototype 3](https://i.imgur.com/jD8fDab.jpg)

The users get missions based on the location and the team leader can enter the answers.

![prototype 4](https://i.imgur.com/apqaEMu.jpg)


## Requirements Table

|#|Requirement|Type|Source|Rank|Effort(in days)|
|----|----|----|----|----|----|
|1|Enter navigation point |Function|UC1|3|3|
|2|Get my location|Function|UC1|2|3|
|3|Navigator tool|Usability|UC1|1|1|
|4|Navigation to finish/start point|Function|UC1|3|2|
|5|View group table|Function|UC1|1|1|
|6|Emergency Button|Function|UC1|2|1|
|7|Login with group name|Function|UC2|2|3|
|8|Start navigation|Function|UC2|3|2|
|9|Operating instructions|Usability|UC2|1|1|
|10|Contact admin|Function|UC2|1|1|
|11|End navigation|Function|US4|2|2|
|12|Mission|Function|US5|2|3|

## Current Efforts
We are using the site Monday to assign work to each team member and keep track on what is being done.
More can be seen on the following picture

![monday](https://i.imgur.com/nCTIkTM.jpg)
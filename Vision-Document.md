#Vision Document

Group Members Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date     | Description  |            Author             |
| --------------- | ----------- | ------------ | ----------------------------- |
| Inception draft | Feb 3, 2017 | First draft. | Guy Coccimiglio               |

## Introduction
We envision a user friendly room booking application where the user interacts with a calendar GUI to easy view bookings and reserve rooms. This application will be usable on all modern web browsers and focuses on efficient and effective live updating of room booking information.

## Positioning

### Business Opportunity
Currently the room booking system used at our university is not easy to use. It is primarily text based and has very minimal features. It requires a helpdesk employee to manually deal with bookings and the responses to requests are not live. This is a poor system for a simple task. We believe that students and faculty would benefit from a more robust and user friendly room booking system.

### Problem Statement
Room booking systems often require an immense amount of human interaction to process requests which is time consuming and costly. Moreover they rarely format the booking information in a manner that is easy to read and interact with. These systems also offer little to no hierarchy of user privileges which means they rely on some form of super user or administrator. These limitations make the system hard to integrate into a real working environment. Moreover these limitations make these room booking systems impossible to implement via a user facing terminal located at the entrance to the rooms. This is problematic for maintenance crews, general users, faculty and administrators.    

### Product Position Statement
Our room booking system is targeted for use by faculty and students of universities or members of a similar organization. Our system will incorporate a full web based GUI that can be integrated into the infrastructure of any modern device with internet access capabilities. We will also offer a controlled hierarchy of users to avoid bottlenecking the functions of the system with a single administrator. The room booking system will also be full automated for general users. If a room is available they can immediately book the room themselves without the need for further human intervention.  

### Alternatives and Competition
Our primary example for comparison is the lab booking system that currently exists at Algoma University. This system offers almost none of the features that we plan to include. It is primarily text based and requires a large amount of human interaction in order to function.

 
## Key High-Level Goals and Problems of the Stakeholders
High-Level Goal | Priority | Problems and Concerns |
--- | --- | --- | ---
Live Updating of room booking information | High | Conflicts will occur if updates are not sent to all users. Live updates need to be fast and efficient to ensure low quality devices do not lag behind. | 
User friendly web based GUI | High | We must support all major web browsers. Mobile accessibility will be a challenge. | 
User privilege hierarchy | High | If privilege level system fails malicious users can harm the system. Bookings can be disrupted. | 	
Efficient use of rooms | Medium | Efficient use of rooms will lead to less conflicts. Automating this system will be difficult if users have restrictive preferences. | 
Booking conflict resolution | Medium | Conflicts are possible but unlikely. We must offer a fast resolution system to deal with conflicts as soon as possible. The time constraint on this process will be a problem. | 		
Room criteria search filtering | Low | We will need a structured description of rooms to allow for standard search criteria. Searching for nonexistent rooms will be an issue. | 

### User-Level Goals
- Students – view booked rooms, book available rooms with low priority
- Faculty – view booked rooms, book available rooms with high priority
- Administrator – manage users, override room bookings, view booked rooms, manage bookings

### User Environment
All users will interact with the system via a web client. Each privilege level will have a different set of features available after logging in. All users must log in to book rooms but anyone can view booked rooms without logging in. 

 
## Product Overview

### Product Perspective
For our purposes the system will reside entirely online. The system could be integrated to work on any device with internet access. The end goal is to have the system available from user facing terminals located at the entrance of each room.  

![Context Diagram](https://github.com/JRud52/Software_Engineering_Project/blob/master/Documents/imgs/ContextDiagram.png?raw=true)
###### Figure vision - 1. Room Booking System context diagram

### Summary of Benefits
Supporting Feature | Stakeholder Benefit
--- | ---
The user can interact with the system entirely via GUI | Ease of use, easy to update and maintain 
Live updating of booking information | Accurate information for all users, reduces booking conflicts
Booking conflict resolution | Automated, reduces human interaction and human error possibilities
Web based interface | Nearly 100% uptime, fully cross platform

### Assumptions and Dependencies

### Cost and Pricing
Free and open source

### Licensing and Installation
GPL - GNU General Public License

## Summary of System Features
* Book rooms via web GUI
* Manage user privilege levels
* Live updating of booking information
* Booking conflict resolution
* Manage room - add new rooms, remove rooms that are no longer available for booking, update room information
* Take rooms out of bookings for maintenance

## Other Requirements and Constraints
Ideally the web GUI will look and function like a calendar where users can see dates and times where they want to book rooms. This system will need 24/7 uptime and cannot be destroyed by outages at the deployment site. Outages may cause unaccounted for conflicts so a check sweep may be necessary on restarts of the system. 

## SDS - Software Design Specification


### Main Goals
- Preparation for clear implementation code.
- Assistance in division of implementation tasks between the team members.
- Assistance in analysis of the designs' correctness.
- Avoid coding cumbersome.
- Planning the system behavior to be organized and efficient.
- Emphasis on developments advised to be of thought preceding the implementation.

## Introduction Document Goals
This document specifies the formats in which we manage the software architecture and design of our project. The purpose of this document is to organize the system diagrams and describe the structure of the various classes interfaces.
This document will provide several views of distribution departments – building the relations between the departments as simple as possible. Connections between the different layer- database, logic, users.

## Main Product Features & Capabilities
|NO|Capability|Capability Description|Risk level|
|---|---|---|---|
|1|Registering teachers to the system|Registration teachers to the application When it's goes online and addit new teachers each year to the DB. The registration will be done by the administrator| Critical|
|2|Registering students and parents to the system|when the student registering to the school the system manager will insert him and his parent to the system (to the DB). The registration will be done by the administrator| Critical|
|3|Forgot Password|The administrator will change the password of the user In case it was forgotten| Critical|
|4|Logout from the site|the user will want to log out for better security of his account (like login from public computers)|Medium|
|5|Select courses|The student will choose the courses he wishes to study according to the list of courses|High|
|6|Generate schedule| The teacher will create a customized time schedule according to the student's requirements|High|
|7|Fill Report| At the end of each third, the student will fill Report that gives the teacher an opinion on the experiences that the student has eve|Medium|
|8|Gallery|Add / delete photos from Gallery|Medium|
|9|Messages|Writing and viewing personal and public messages|Medium|
|10|Distribution|distribute by firebase console|Critical|


## Related Documentation
- [Risk Management](https://github.com/esty6u/STORY-OF-LIFE/wiki/Risk-Management)
- [user manual](https://github.com/esty6u/STORY-OF-LIFE/wiki/User-Manual)
- [SRS](https://github.com/esty6u/STORY-OF-LIFE/wiki/SRS)
- [SDS Review Summary](https://github.com/esty6u/STORY-OF-LIFE/wiki/SDS-Review-Summary)
## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

## Deployment Diagrams:
![deployment diagram](https://i.imgur.com/oMhTDCG.jpg)

## Product Distribution
for the product distribution we use [FireBase](https://firebase.google.com/)
# CRC Cards & Class Diagrams

## USER
|Responsibilities|Collaborators|
|---|---|
|knows it's user name||
|knows it's password||
|knows it's type and permission||
|Computes Authentication for user by username|Database|

## Student
|Responsibilities|Collaborators|
|---|---|
|knows it's name||
|knows it's id||
|knows it's studing year||
|knows it's grade chart||
|Enter sarvey|Database/Teachers|
|Read massages|Teachers/system manager|

## Parent
|Responsibilities|Collaborators|
|---|---|
|knows it's name||
|knows it's id||
|Enter signature|Database/Teachers|
|Read massages|Teachers/system manager|

## Teacher
|Responsibilities|Collaborators|
|---|---|
|knows it's name||
|knows it's id||
|know it's profession||
|Read/write massages|students/parents/system manager|
|initialize studend program |students|

## Course
|Responsibilities|Collaborators|
|---|---|
|knows it's name||
|knows it's code||
|know it's teacher||
|know it's class||
|knows it's studing year||
|add/delete course |administrator|

## Administrator
|Responsibilities|Collaborators|
|---|---|
|create user|student/parent/teacher|
|add/delete course |teacher|
|reset password|student/parent/teacher|

## Class Diagram:
![class diagram](https://i.imgur.com/stTQVz2.jpg)
[for bigger picture press here](https://i.imgur.com/stTQVz2.jpg)

## Behaviour : Sequence and/or State Diagrams
![statechart diagram](https://i.imgur.com/A40BUur.jpg)
[for bigger picture press here](https://i.imgur.com/A40BUur.jpg)



## Persistence
1. The application's data and the information about the students will be stored in a database placed at the organization’s server firebases.
2. When the device is connected the data base synchronizes the local data changes in real time.
## Non-functional Requirements
1.	Maintainability - The customer is given the ability to change the product according to his requirements.
2.	Easy to use API and force using minimal set of clicks for every action.
3.	Security - The information stored in the database will be kept confidential and will not be exposed out. Only authorized users, the administrator and the code writers, are the ones who can be exposed to this information.
4.	The application view should be good looking and attractive for the users.
5.	Personal messages will be removed only by an authorized user.
6.	Public messages will be removed only by the administrator.

## Security
User authentication system will be on the application to prevent unknown person enter, including the Firebase security system that should keep the data safe.


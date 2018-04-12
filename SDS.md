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
||Capability|Capability Description|Risk level|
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
- Risk Management
- [user manual](https://github.com/esty6u/STORY-OF-LIFE/wiki/User-Manual)
- sds
- SDS Review Summary
## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

## Deployment Diagrams
## Product Distribution
for the product distribution we use [FireBase](https://firebase.google.com/)
## CRC Cards & Class Diagrams
## Behaviour : Sequence and/or State Diagrams
## Persistence
1. The application's data and the information about the students will be stored in a database placed at the organization’s server firebases.
2. When the device is connected the data base synchronizes the local data changes in real time.
## Non-functional Requirements
## Security
User authentication system will be on the application to prevent unknown person enter, including the Firebase security system that should keep the data safe.

## Wireframes

## Risk Management
|No|Risk|Severity|Steps to reduce risk|
|---|---|---|---|
| 01 | One on the team is sick| Medium |the others team members will work extra time to compensate the sick team member|
| 02 | Hard to make a meeting with the management| High |the both side will need to come one towards the other|
| 03 | Hard to make a team meeting| low |our team will decided on 2 weekly days for meeting|
| 04 | Change in team members Because of disagreement| low |We will talk about the problem and try to compromise . if we wasn't find solution we will contact the course staff for consultation|
| 05 | Customer will change his requirements| Medium |We will meet with the customer several times and verify the requirements|
| 06 | Project too complex| low |choosing a proper future-proof plan for the project|
| 07 | Lack of knowledge| Medium |we research and study, request help when needed|
| 08 | Database fall | High| in the class we will learn how to restore it |
| 09 | Unreachable Internet | Medium| when there isn't a connection to the Internet the application will alert on it and will not enter |
| 10 | A student were inserted twice to the DB | low | The system manager can delete students that were inserted twice |
| 11 | student doest insert a survey | High | the teacher will see and inform him (optional : the application will remind him) |
| 12 | teacher replace | Medium | The system manager will remove the teacher user |
| 13 | system manager replace | High| The system manager will make a new system manager and the new one will remove the system manager we want to replace |
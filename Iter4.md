## Iteration Goals
we will put relevent to this user stories:
- US17 A parent will be able to sign the certificates he was asked to sign.
- US18 The administrator will be able to reset the user password.
- US19 A teacher will be able to enter the gallery and view pictures.
- US20 A student will be able to enter the gallery and view pictures.

#### Design
- Administrator, student, teacher gallery page
- parent - sign about the certificates he was asked to sign

#### Functionalty
- administrator will be able to reset the user password
- teacher - upload pictures to the gallery
- teacher, student- view pictures from the gallery 
- Parent certification system.   

## Team Roles
* [Yaki](https://github.com/yakimartin) - The representative of the team who always in contact with the organization.
   to.
* [Michal](https://github.com/michalbn) - responsibilty to manage the schedule time of the development.
* [Miriam](https://github.com/miriamsade11) - The "brain behind the scene" responsibilty of building the complexity 
  algurithms in the system.
* [Esty](https://github.com/esty6u) - The team's design artist - responsible for everything related to the app design 
  ,responsible also for building the application according to user convenience.
* [Rotem](https://github.com/RotemC1990) - The project's safety officer - responsible for checking the performance of the 
 tasks according to the schedule and performing the tests of the system.

## Task Management
* [Main Task Board](https://github.com/esty6u/STORY-OF-LIFE/projects/2)

### Total Estimation
* 20/6/18
### Screen Shots of Task Board
- before:
![before](https://image.ibb.co/ghSu9d/38.png)

- middle:
![mid](https://image.ibb.co/jojAFJ/39.png)

- after:
![after](https://image.ibb.co/mff22y/40.png)

## Documantion
- [itr 3](https://github.com/esty6u/STORY-OF-LIFE/wiki/iter3)
- [itr 2](https://github.com/esty6u/STORY-OF-LIFE/wiki/Iter2)
- [itr 1](https://github.com/esty6u/STORY-OF-LIFE/wiki/Iter1)
- [ZFR](https://github.com/esty6u/STORY-OF-LIFE/wiki/Iter0-ZFR)
- [Prototype](https://github.com/esty6u/STORY-OF-LIFE/blob/master/PrototypeStory.vp)
- [SDS](https://github.com/esty6u/STORY-OF-LIFE/wiki/SDS)


## CRC Cards
in this iteration we will focus on User and Admin , Student , Teacher CRC Cards . you can see the cards in this [Link.](https://github.com/esty6u/STORY-OF-LIFE/wiki/SDS#crc-cards--class-diagrams)

## Points summary
- add button to reset the user password.
- add button to enter the gallery and view pictures.
- add button to upload pictures to the gallery.
- Save pictures on database.
- Create the functionality of building the gallery board. 
- Create the functionality of building the sign on the certificates board.

## Code review
During Iteration 4 we encountered a number of problems in: "Assessment and measurement", "Important stations" ,"The story of the life of the semester"- All these belong to the student page.
In addition, we had internal problems in the team such as differences of opinion and lack of cooperation.

## Testing
Scenario for testing.
 - US17 A parent will be able to sign the certificates he was asked to sign.
    - enter to certificates section.
    - press on the check box
    - check if its save on DB. 
 - US18 The administrator will be able to reset the user password.
    - enter to reset passworde section.
    - select user and change his password.
    - check if DB is update
 - US19, US20 - The teacher/pstudent will able to enter the gallery and view pictures
    - enter to gallery section.
    - check if the pictures exist. 

## Deployment
you can see our devolopment at this moment in this [Link]()
- Not yet available

## Feedback from client
They did not manage to meet us but they will give us feedback on the presentation day (Wednesday)

## Process&Methods
we all using Visual Studio Code to work on the app, our main programming language is angular2 and we merge the codes with pull and push commands by using the git commands and commit them.

## Risk Treatment
- Application load - Great work with good algorithms made us achieve a great preforms.
- Lack of knowledge of developments software - Lots of reading on internet really improve us and our knowledge with visual code tools.
- Unfamiliarity with the development environment - Pretty the same as above.
- Going off schedule - Great scheduling and lots of hours working on app would make us complete the app at the time.

## Security
firebase autentication for user login , password less then 6 are not exepteble.
# Use Case Scenarios for Phase 1

## Use case name: Applying to University
\
Actor(s): Prospective student\
Description: Process that you have to take to apply to UD\
Triggering event: Prospective student wants to apply to UD\
Trigger type: External
---------------------------------------------------------------------------------------------------------
1. Prospective student finds instructions for submission on portal          |   UD portal gives information
2. Prospective student completes the application form along with their      |   Information read and sent to the university through portal
    college essay, possibly their test reviews and teacher reccomendations  |
    and then clicks submit                                                  |
3. University of Dayton employee's log in to the secure portal,             |   UserID, Application read
    find the prospective students application, and determine if they        |
    will be accepted or rejected.                                           |
4. Prospective student is notified of their registration status             |   UD portal sends information to prospective student

![Image of use case diagram for applying to university](/Phase%201/images/phase1ApplicationUseCase.png)
## Use case name: Scheduling classes
---
Actor(s): Student, Advisor\
Description: Process that you have to take to apply to classes\
Triggering event: Student applies for classes\
Trigger type: External
---------------------------------------------------------------------------------------------------------
1. Meet with advisor                                                        |   
2. Acess email with verification code from advisor to use for registration  |   UserID, password
3. Log in to the portal using UD credentials                                |   UserID, password
4. Register using verification code from email                              |   Portal reads verification code
5. Schedule classes via the portal tools                                    |   Scheduling webpage
6. Correct any conflicts or class unavailabilities                          |   Scheduling webpage
7. Click submit                                                             |   Confirmation webpage

![Scheduling classes use case diagram](/Phase%201/images/phase1SchedulingClassesUseCase.png)

## Use case name: Dropping a class
Actor(s): Student, advisor\
Description: Process for dropping a class\
Triggering event: Student emailds advisor about dropping a class\
Trigger type: External
---------------------------------------------------------------------------------------------------------
1. Email and or meet with Advisor                                           |   UserID, password to log in to email
2. Review reasons for wanting to drop a class                               |   Email
3. Advisor approves or rejects                                              |   Email
4. If approved, log in to student Portal                                    |   Portal student webpage
5. Acces drop form                                                          |   Drop form webpage
6. Complete form and submit                                                 |   Portal reads submission
7. Recieve confirmation                                                     |   Confirmation webpage

![Dropping Class use case diagram](/Phase%201/images/phase1Dropping%20a%20Case%20Use-case.drawio.png)

## Use case name: Final class grade submission
Actor(s): Faculty/Staff\
Description: Inputting student's final grades\
Triggering event: End of semester, when final grades are due.\
Trigger type: External, date
---------------------------------------------------------------------------------------------------------
1. Instructor reviews all students final grades to ensure accuracy          |   Canvas or personal notes
2. Instructor accesses facualty Portal                                      |   UserID, password
3. Access the student class list for the desire course                      |   Course webpage
4. Inputs final grades for each student                                     |   Student registration webpage
5. Reviews inputs to ensure accuracy                                        |   Student registration webpage
6. Clicks submit                                                            |   Confirmation webpage

![final Grade Submission use case diagramn](/Phase%201/images/Phase1-UseCaseDG-FinalGradeSub.png)

## Use case name: Changing your major
Actor(s): Student, advisor, department or dean\
Description: Process for student changing a major\
Triggering event: Student wishes to change their major\
Trigger type: External
---------------------------------------------------------------------------------------------------------
1. Student schedules meeting with advisor                                   |   Email, portal
2. Reviews reasons for change with advisor                                  |   UserID, password
3. Advisor accesses student information                                     |   
4. Advisor approves                                                         |   Email
3. Submit a formal "major change form"                                      |   UserID, password
6. Get approval from the relevant department or dean                        |   
5. Staff updates student's major                                            |   Student information webpage
6. Receives confirmation                                                    |   Confirmation webpage

![Changing major use case diagram](/Phase%201/images/phase1Change%20major%20Use-case.drawio.png)

## Use case name: Viewing your unoffical transcript
Actor(s): Student\
Description: Process a student takes to view their unoffical transcript\
Triggering event: Student clicks unoffical transcript request on student Portal\
Trigger type: External
---------------------------------------------------------------------------------------------------------
1. Student logs into student Portal                                         |   UserID, password
2. Student requests unoffical transcript                                    |   Student portal webpage
3. Confirm request                                                          |   Unoffical transcript request webpage
4. Confirmation and access                                                  |   Unoffical transcript request webpage

## Use case name: Viewing your offical transcript
Actor(s): Student\
Description: Process a student takes to view their offical transcript from third party site.\
Triggering event: Student clicks offical transcript request on student Portal\
Trigger type: External
---------------------------------------------------------------------------------------------------------
1. Student logs into student Portal                                         |   UserID, password
2. Student requests official transcript                                     |   Student portal webpage
3. Portal redirects student to parchment                                    |   Parchment webpage
4. Authenticates to parchment with UD credentials                           |   Parchment webpage
5. Confirmation of your request is displayed                                |   Parchment confirmation webpage
6. Parchment reviews request                                                |   
7. Transcript is emailed                                                    |   Email

![Viewing Official Transcript Use case diagram](/Phase%201/images/Phase1-UseCaseDG-ViewOffTransc.png)

## Use case name: Graduation application
Actor(s): Student\
Description: Process a student takes to apply for graduation\
Triggering event: Student applies for graduation\
Trigger type: External, date
---------------------------------------------------------------------------------------------------------
1. Student logs into student Portal                                         |   UserID, password
2. Student fills out graduation application                                 |   Student portal webpage
3. Student recieves confirmation                                            |   Confirmation webpage
4. Application is reviewed                                                  |   
5. Student recieves approval or rejection for graduation                    |   Email

![Graduation Application use case diagram](/Phase%201/images/Phase1-UseCaseDG-GradApp.png)
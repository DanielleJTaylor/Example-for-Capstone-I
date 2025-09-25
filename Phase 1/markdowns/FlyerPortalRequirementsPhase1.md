# 1. Introduction
## a. Purpose 
The Flyer Portal is intended to give University of Dayton students, factulty/staff, and prospective students the ability to navigate seamlessly through campus life by allowing individuals to schedule and withdraw from classs, view and submit final grades, change majors, view transcripts, apply for graduation, or begin your journey at UD by applying for enrollment!

## b. Scope 
This project will cover the different courses of action individuals can make using the Flyer Portal. The following include the baselines for the project:

- Submission of prospective student applications.
- Student course registration given advisor code.
- Submission of course information via faculty/staff.
- Changing of major(s) by student given advisor approval.
- Submission of final grades by professors for students to view.
- Student course withdrawl given faculty/staff approval.
- Student submission of application to graduate.
- Student viewing their transcript.

## c. Definitions & Acronyms 
UD - University of Dayton
Advisor - Academic Advisor


## d. References
Some high level processes were inspired from the current workflow of the University of Daytons "Porches" solution.


## e. Overview
There are two other sections in this document that go over the overall description of the product and examples of how the system works. Section 2 goes over the product functionality, user characteristics, constraints, and assumptions. Section 3 covers use case examples and diagrams.

# 2.  Overall Description
## a. Product Perspective
As of right now, there isnt a system being implemented so we do not have a product perspective.

## b. Product Functions 

1. Portal for potential students to apply to the univerity
2. Advisor is given a code to give to students to allow them to register for classes
3. Professor inputting class information (student id, class description, time, location, prerequisites)
4. View of avaiable class during registration
5. Student register (refuse registration if student does not meet reguirements like major, prerequisites, or year)
6. Transciption showing classes student has already taken and is currently taking (shows the status of class in progress or complete, GPA, and credit hours)
7. Student withdraw from class, require advisor approval
8. Student changing major, require advisor approval
9. Final class grade submission by professor for student to view
11. Student graduation, require staff approval
10. Student viewing their transcript

## c. User Characteristics
1. Prospective Student
    - Has access to process involving submission of application to the university.
2. Student
    - Can access the processes for applying for graduation, withdrawing from class, *viewing* transcripts, changing majors, and course registration. 
3. Faculty/Staff
    - Has greater authority to read/write (submit) student related information to the system specific to the type a role. 

## d. Assumptions
We are assuming that a person assigned to a faculty/staff role is strictly in whatever role they are assigned to (i.e. there is no user that can technically have both roles.)

# 3. Systems Analysis
## a. Context Level Data flow diagram
![Image of context level Data Flow Diagram for Flyer Portal system.](/images/CPS310-Group3-ContextDFDProject1.png)

## b. Context Level Entity Relationship Diagram
The following is the context level entity relationship diagram!
![Content level ER diagram for flyer portal system.](/images/Phase1%20E-R%20Model.png)
## c. Use Cases
To access the use case examples, navigate to [this page](/markdowns/Phase1UseCaseScenarios.md).

# Diagram 0 breakdown

[i. Process Specifications](#process-specifications) \
[ii. Data Store Descriptions](#data-store-descriptions)\
[iii. Data Flow Descriptions](#data-flow-descriptions)\
[iv. Data Element Descriptions](#data-element-descriptions)
---------------------------------------------------------------------------------------------------------

## External Entities

---------------------------------------------------------------------------------------------------------
Student\
Prospective Student\
Faculty\
Staff\
Departments


---------------------------------------------------------------------------------------------------------

## Process Specifications

---------------------------------------------------------------------------------------------------------
Application Management                                                    

1. Apply for Graduation              
Description: Handles student graduation requests.\
Input Data Flows: Requests Action, Gives Information       
Output Data Flows: Graduation Confirmation

2. Change Majors                                                      
Description: Processes requests for changing majors.\
Input Data Flows: Requests Action                                
Output Data Flows: Major Change Confirmation

3. Course Registration & Withdrawal                                   
Description: Manages student requests for course registration and withdrawal. Checks availability, prerequisites, and updates student records.\
Input Data Flows: Requests Action, Available Courses                  
Output Data Flows: Registration Confirmation, Withdrawal Confirmation

4. View Transcript                                                    
Description: Allows students to view their transcripts.\
Input Data Flows: Gives Information, View Transcript                  
Output Data Flows: Displayed Transcript

5. Get Course Information                                             
Description: Retrieves course-related information from departments.\
Input Data Flows: Request Course Information, Send Course Information 
Output Data Flows: Information Related to Courses

6. University Application                                             
Description: Processes university applications from prospective students.\
Input Data Flows: Apply to University                                 
Output Data Flows: Application Confirmation, Prospective Student Apps

7. Add Course                                                         
Description: Allows staff to input new courses.\
Input Data Flows: Input Course Information                            
Output Data Flows: Sends Confirmation, Stored Course Information

8. Input Final Grades                                                 
Description: Allows faculty to enter final grades for students.\
Input Data Flows: Input Final Grades                                  
Output Data Flows: Sends Confirmation, Stored Grades

9. Confirm or Deny Admission                                          
Description: Decides admission status based on processed applications.\
Input Data Flows: Send Applications, Input Admission Decision         
Output Data Flows: Admission Confirmation, Rejection Notification

---------------------------------------------------------------------------------------------------------


## Data Store Descriptions

---------------------------------------------------------------------------------------------------------
Id | Name                      |  Description                                               | Associated Data Structure


D1. Course Information         |  Stores course details provided by departments.            | Course_Record: (Course ID, Course Name, Credits, Instructor, Schedule)


D2. Inc. Student Applications  |  Stores incoming applications from prospective students.   | Application_Record: (Application ID, Student Name, Student ID, Program Applied, Status)


D3. Student Transcript         |  Stores transcripts and records for students.              | Transcript_Record: (Student ID, Course List, Grades, GPA)


---------------------------------------------------------------------------------------------------------

## Data Flow Descriptions

---------------------------------------------------------------------------------------------------------

Name: Apply to University\
Description: Application form submitted by prospective students.\
Source: Prospective Student\
Destination: Process 6 (University Application)\
Associated Data Structure: Application_Record (Application ID, Student Name, Student ID, Program Applied)\
Comments: Must include all required fields.


Name: Application Confirmation\
Description: Confirmation email sent to prospective student.\
Source: Process 6\
Destination: Prospective Student\
Associated Data Structure: Notification (Status, Message)\
Comments: Sent via email.


Name: Prospective Student Application\
Description: Processed student applications for admission.\
Source: Process 6\
Destination: D2 (Inc. Student Applications)\
Associated Data Structure: Application_Record\
Comments: Stored in database for review.


Name: Send Applications\
Description: Forwarded applications for admission review.\
Source: D2\
Destination: Process 9 (Confirm/Deny Admission)\
Associated Data Structure: Application_Record\
Comments: Must be validated before sending.


Name: Input Admission Decision\
Description: Admission decision made by the administration.\
Source: Process 9\
Destination: D2 (Inc. Student Applications)
Associated Data Structure: Admission_Decision (Application ID, Decision, Date)\
Comments: Decision saved for future reference.

Name: Request Course Information\
Description: Request sent by Flyer Portal for courses.\
Source: Process 5\
Destination: Department\
Associated Data Structure: Course_Request (Course ID, Term)\
Comments: Valid course ID required.


Name: Send Course Information\
Description: Course data sent from departments.\
Source: Department\
Destination: Process 5\
Associated Data Structure: Course_Record\
Comments: Must be approved by Department.


Name: Information Related to Courses\
Description: Prepared course data.\
Source: Process 5\
Destination: D1 (Course Information)\
Associated Data Structure: Course_Record\
Comments: Stored for student access.


Name: Available Courses\
Description: Course list retrieved from the database.\
Source: D1\
Destination: Process 3 (Course Registration & Withdrawal)\
Associated Data Structure: Course_List (Course ID, Name, Instructor, Schedule)\
Comments: Available courses for the term.


Name: View Transcript\
Description: Request for viewing student transcripts.\
Source: Process 4\
Destination: D3 (Student Transcript)\
Associated Data Structure: Transcript_Request (Student ID)\
Comments: Must be authorized by the student.


Name: Gives Information\
Description: Information provided by the user.\
Source: Student\
Destination: Process 4 (View Transcript)\
Associated Data Structure: Student_Info (Student ID, Request Type)\
Comments: Validation required.


Name: Input Course Information\
Description: Staff adding new courses.\
Source: Staff\
Destination: Process 7 (Add Course)\
Associated Data Structure: Course_Record\
Comments: Course ID must be unique.


Name: Sends Confirmation\
Description: Notification sent after course addition.\
Source: Process 7\
Destination: Staff\
Associated Data Structure: Notification (Status, Message)\
Comments: Sent after successful entry.


Name: Input Final Grades\
Description: Faculty providing grades.\
Source: Faculty\
Destination: Process 8 (Input Final Grades)\
Associated Data Structure: Grade_Record (Student ID, Course ID, Grade)\
Comments: Must be completed by the deadline.



Name: Sends Confirmation\
Description: Confirmation of grade submission.\
Source: Process 8\
Destination: Faculty\
Associated Data Structure: Notification (Status, Message)\
Comments: Sent via portal message.


Name: Requests Action\
Description: Various actions requested by students.\
Source: Student\
Destination: Processes 1, 2, 3\
Associated Data Structure: Request (Action Type, Student ID)\
Comments: Must specify action type.

---------------------------------------------------------------------------------------------------------
## Data Element Descriptions
---

**Name: Student Identification Number**\
Alias: Student ID\
Description: Uniquely identifies a student who attends the University of Dayton.\
Data Type: Numeric (Base and Coninuous)\
Length: 10\
Input Format: 9(10)\
Output Format: 9(10)\
Default Value: None\
__Validation Criteria__\
Lower Limit -> 0000000000\
Upper Limit -> 9999999999


Comments: The Student ID must be unique and cannot be null.

**Name: Course Identification Number**\
Alias: Course Number\
Alias: Course ID\
Description: Uniquely identified a course offered at the University of Dayton.\
Data Type: Alphanumeric (Base and Discrete)\
Length: 6\
Input Format: X(6)\
Output Format: X(6)\
Default Value: None\
__Validation Criteria__\
Example Value and Meaning:\
CPS310 -> Three letter course category followed by three numbers coressponding to the specific class.

Comments: The Course Number must be unique and cannot be null. It also must be assigned a teacher.

**Name: Admitted Student**\
Alias: Admitted\
Description: Determines if a student has been admitted into the University of Dayton.\
Data Type: Numeric (Base and Discrete)\
Length: 1\
Input Format: 9(1)\
Output Format: 9(1)\
Default Value: 0\
__Validation Criteria__\
Values and Meanings:\
0 -> Not Admitted\
1 -> Admitted\

Comments: N/A


**Name: Final Course Grade**\
Alias: Grade\
Description: The final course grade for a student entered by a faculty/staff member.\
Data Type: Alphabetic (Base and Discrete)\
Length: 1\
Input Format: X(1)\
Output Format: X(1)\
Default Value: A\
__Validation Criteria__\
Values and Meanings:\
A -> Highest Grade 90-100%\
B -> 80-89%\
C -> 70-79%\
D -> 60-69% (Passing)\
F -> Lowest Grade 50-59% (Fail)\

Comments: In this case, there is no plus/minus system only letter grades.

**Name: Course Withdrawl**\
Alias: Withdraw\
Description: Identifier to show whether or not a students request to withdraw from a course has been processed.\
Data Type: Numeric (Base and Discrete)\
Length: 1\
Input Format: 9(1)\
Output Format: 9(1)\
Default Value: 0\
__Validation Criteria__\
Values and Meanings:\
0 -> Not Withdrawn\
1 -> Withdrawn\

Comments: N/A

---
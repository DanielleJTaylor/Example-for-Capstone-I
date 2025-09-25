## Department
Statechart Needed? ❌ No.

Reason:
Department is a mostly static entity — it holds information (name, head, ID) but doesn’t change states dynamically. Updates to a department are simple attribute changes, not lifecycle state changes.

## Employee
Statechart Needed? ✅ Yes, simple one

Reason:
Employee could have different states, especially based on roles or employment status (e.g., Active, On Leave, Retired).

Suggested Statechart States:
Created → Active → On Leave → Retired

[Employee Diagram](/group-03-repository/Phase%203/images/Phrase3_Employee.drawio.png)

## Course
Statechart Needed? ✅ Yes, optional

Reason:
Course could change states across a lifecycle: Created → Open for Enrollment → Closed → Archived.

Suggested Statechart States:
Created → Open → Closed → Archived

[Course Diagram](/group-03-repository/Phase%203/images/Phrase3_Course.drawio.png)

##  Student
Statechart Needed? ✅ Yes

Reason:
A Student changes states throughout the university process: Applied → Enrolled → Active → Graduated → Dropped Out.

Suggested Statechart States:
Applied → Enrolled → Active → Graduated / Dropped Out

[Student Diagram](/group-03-repository/Phase%203/images/Phrase3_Student.drawio.png)

## Transcript
Statechart Needed? ❌ No

Reason:
Transcript is more of a record or data store. It holds data (courses, GPA) but does not change states — it just gets updated.

## ProspectiveStudent
Statechart Needed? ✅ Yes

Reason:
A ProspectiveStudent has clear lifecycle states: Applicant → Accepted → Enrolled or Rejected.

Suggested Statechart States:
Applicant → Accepted → Enrolled
or
Applicant → Rejected

[Applicant Diagram](/group-03-repository/Phase%203/images/Phrase3_ProspectiveStudent.drawio.png)
As I am working through each PBI, I will be adding some screenshots and extra context/proofs that may be helpful to users.

## PBI #2 Feature: Database tables for claims, courses, documents and payments.
Oracle APEX has an SQL Workshop where you can work with databases directly through the browser. This is where I worked with Claude.AI to build my first SQL script with the 7 required tables. Part of my Acceptance Criteria was to ensure not allow a status that does not exist to run, and the command in the following screenshot shows that this was accomplished.
<img width="1920" height="880" alt="PBI2 Evidence" src="https://github.com/user-attachments/assets/96047371-a9b2-4c4e-a705-475f6fc33295" />

## PBI #3 Feature: Fictional sample data for employees and claims
This PBI was following much of the same process as previous. Including the example data given to us in our instruction document, Claude.AI gave me some fictional sample data that I could include in my application. The script commands shown ensure that 1. The table runs without error/duplication and 2. That every role has at least 1 user.
<img width="1920" height="880" alt="PBI3Proof2" src="https://github.com/user-attachments/assets/22cae86d-e342-4a4e-b9ac-57c863d6b667" />
<img width="1920" height="880" alt="PBI3Proof2" src="https://github.com/user-attachments/assets/687bf253-5d95-4a96-b8ee-499783094011" />

## PBI #4 Feature: Role-based sign in
Now that the basics of the SQL data was done, there was a focus on building the pages themselves. This is made extremely easy without having to fully write out the code for each page, and authorization for each role so they could not see pages they shouldn't was linked in each entries Authorization Schema.

Initially though, when I logged into each page, I was getting this blank page without any labels or access to proper pages.
<img width="1920" height="880" alt="PBI4Bug" src="https://github.com/user-attachments/assets/d768c024-254d-4902-b12c-64327a9debf3" />

Claude.AI was able to help me figure out that it was because when I set up the usernames they were set as the full email address' (jellis@example.com). The EMPLOYEE table does not look for the full address, only the beginning portion (jellis). 
The fix was to adjust the SQL within the Application Computations with a command that would ignore every character after the @ symbol. Which, fixed my issue 
<img width="1920" height="1750" alt="PBI4BugFix" src="https://github.com/user-attachments/assets/e0019ae3-3610-4207-a739-7c0ebefff738" />

Results: 
<img width="1920" height="880" alt="PBI4HR" src="https://github.com/user-attachments/assets/1d9fc4bd-a843-4b3e-afd6-68dbbafb871c" />
<img width="1920" height="880" alt="PBI4Manager" src="https://github.com/user-attachments/assets/398dd7c3-b67b-4e39-b0eb-df2047f41b82" />
<img width="1920" height
<img width="1920" height="880" alt="PBI4Payroll" src="https://github.com/user-attachments/assets/9ddffcda-0b92-4ac2-a8ba-52ef7bed9fe8" />
="880" alt="PBI4Emp" src="https://github.com/user-attachments/assets/b829540e-5f4a-43ca-bdbc-f533185ed1ad" />

What occurs when a page that cannot be accessed is loaded:
<img width="1920" height="996" alt="PBI4Error" src="https://github.com/user-attachments/assets/ec5bd9c7-cabc-4ebc-961d-ed76de9290e9" />

## #5 Feature: Claim form with courses saved as a draft

## #6 Feature: Upload proof of payment and grade reports

## #7 Feature: Submit a claim and track its status

## #8 Feature: Manager review of educational purpose

## #9 Feature: HR review with term and annual limit calculation

## #10 Feature: Payroll records payment

## #11 Feature: Claim history of who, what, when and why.

## #12 Feature: Test the workflow with the sample claims
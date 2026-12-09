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
Here I added 2 pages, the My Claims report and the Claims form. My claims is what is visible to all employees so they can see/edit/create claims while the Claims form is where they would input the information for their claims. Since we want all employees to be able to make/edit their own claims, every user has access to these pages. 

At this stage, our form has 6 columns:School name, Academic term, Term Start/End dates, Purpose Statement and Status. Status is blank for now, but our other columns are all value required text areas, as shown in the screenshot below, an error will occur if the boxes are left blank. 

Also in our Claims report is a table detailing courses, in which rows can be added, deleted, or edited. They also have rules set for what information can be accepted into them.
<img width="1580" height="236" alt="PBI5CourseTable" src="https://github.com/user-attachments/assets/51b37b55-f33f-4047-888d-8c8d6e980148" />
<img width="245" height="40" alt="PBI5Badamt" src="https://github.com/user-attachments/assets/581af4d6-6c3f-405a-b9ab-00b42bda21f7" />
<img width="1920" height="880" alt="PBI5Addrows" src="https://github.com/user-attachments/assets/e83a032c-47c3-40c7-819c-8813224b3b36" />

The My Claims page features a table where users can see their claim information, including Status, submitted date and Approved Amount columns. Our focus here was making sure the Status column showed as a draft until the form could actually be submitted. 
<img width="1920" height="880" alt="PBI5" src="https://github.com/user-attachments/assets/a0d6f563-74e8-441b-afab-a0ad4c058559" />

## #6 Feature: Upload proof of payment and grade reports
As part of the claims processes, employees need to be able to upload receipts and grade report documents for review. And reviewers need to be able to access/download them. When documents are uploaded, they get added to a list that shows the File name, type, upload date and courses covered. They also cannot be altered after they are submitted. 
<img width="1920" height="880" alt="PBI6Adddoc" src="https://github.com/user-attachments/assets/de7ff113-ce33-404e-886c-92762e0798ba" />
<img width="1920" height="880" alt="PBI6NoChange" src="https://github.com/user-attachments/assets/899e2735-f142-455e-9353-b886c95f09f2" />

## Bug Fix: Add returned_content_has column to CLAIM table
Since this was the halfway point of my backlog, I asked Claude.AI for some help in analyzing the work I had so far to double check that everything was running smooth. The bug itself is the lack of a returned_content_has column, which would ensure that courses/purpose has to be changed before a claim can be resubmitted to the manager. It was a small bug, so fixing it was as easy as Claude.AI getting me an updated 01_create_tables.sql file and running an ALTER TABLE sql command. 

## #7 Feature: Submit a claim and track its status
To be able to submit/track status claims, Claude.AI provided me with an sql file 03_workflow_package which checks that the claim is ready by running multiple checkpoints then moves it through the process of getting to a manager, then to HR, then Payroll while also updating/writing the history log of the process. 

## #8 Feature: Manager review of educational purpose
Then I began work on the placeholder pages previously created, starting with Manager Review. For this we had the Manager review list and the Review page itself. 
The Review page is where the Return, Endorse, and Decline buttons are for managers to decide on claims. They can also download any files an employee uploaded here, and any declines/returns that do not have a reason will throw an error. 


## #9 Feature: HR review with term and annual limit calculation
Now we have the HR review, with a Review list and Review page. Review page is where HR can Approve, decline or return claims to managers. They can also suggest eligibility based on grades and courses. 
For employees, they can see the reason the claim was returned/denied and the purpose HR claimed. 


## #10 Feature: Payroll records payment
Payroll must be able to record the payments that are approved, so they have a list page that shows them claims that are awaiting payments or were recently paid. Payroll also can Record payments based on if they failed or were successful, in which the claim will either be deleted from the list or stay on the list with the issue stated.

## #11 Feature: Claim history of who, what, when and why.
Since 03_workflow_package writes the history of the workflow, we can make a Claim history page in our web pages. Claude.AI aided me by providing a 04_history_protection sql file so that changes could not be made to the history page itself, and I added history to the employee, HR, Manager, and Payroll pages. 

## #12 Feature: Test the workflow with the sample claims
Finally, it was running the full workflow through each page, ensuring everything either worked or showed proper errors when they were supposed to. I also re-ran some previous sql commands to check that nothing had broke within my tables. I ran these during development mostly but did two final full checks before I considered the prototype complete. 
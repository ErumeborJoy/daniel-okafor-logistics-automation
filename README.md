# daniel-okafor-logistics-automation
Daniel Okafor Logistics – Job Application Automation System

Project Overview

The Daniel Okafor Logistics Automation System is a workflow automation project developed using n8n, Google Forms, Google Sheets, and Gmail as part of practical training with TS Academy.

The system automates key stages of the job application process, including application collection, applicant acknowledgement, HR notifications, experience-based candidate categorisation, application status tracking, and interview invitations.

The project demonstrates how workflow automation can streamline repetitive recruitment operations and improve communication between applicants and HR teams.

Problem Statement

Manual recruitment administration often involves repeatedly checking application spreadsheets, acknowledging applications individually, forwarding candidate information to HR, and sorting applicants according to experience.

These repetitive activities can consume valuable time and delay communication with candidates.

This project explores how an integrated automation workflow can simplify these processes.

Solution

A Google Form serves as the application interface, while Google Sheets stores applicant information and tracks processing status.

An n8n workflow periodically retrieves application records, processes eligible submissions, sends automated emails through Gmail, categorises candidates based on years of experience, and updates the spreadsheet.

Candidates with at least three years of experience are routed to the interview invitation stage.

Technologies Used

Technology| Purpose
n8n| Workflow orchestration and automation
Google Forms| Job application data collection
Google Sheets| Application storage and status tracking
Gmail| Automated applicant and HR communication

Workflow Implementation

1. Application Collection

Applicants submit their information through a Google Form, including their contact details, preferred position, years of experience, location, CV or portfolio link, and reason for applying.

2. Data Storage

Form submissions are automatically recorded in Google Sheets. Additional columns, "Automation Status" and "Category", are used to track processing and candidate classification.

3. Scheduled Workflow Execution

An n8n Schedule Trigger initiates the workflow every five minutes. Manual execution is also available for testing.

4. Application Retrieval and Status Management

The workflow retrieves application records from Google Sheets and checks their processing status before proceeding. Eligible records are marked as processing.

5. Automated Email Notifications

Gmail integrations handle two communication tasks:

- Applicant acknowledgement emails confirming receipt of applications.
- HR notification emails containing submitted applicant information.

6. Rule-Based Candidate Categorisation

An n8n Rules node categorises applicants according to their years of experience:

Experience| Category| Next Action
0–2 years| Entry Level| Update application category and status
3–5 years| Mid-Level| Update category and route for interview
6+ years| Experienced| Update category and route for interview

7. Interview Invitation

The Mid-Level and Experienced branches are combined using an n8n Merge node configured in Append mode.

The resulting candidate stream proceeds to a Gmail node that sends interview invitation emails to applicants meeting the three-year experience threshold.


## Workflow Architecture

The workflow follows these seven stages:

**Stage 1: Application Collection**
Google Forms → Google Sheets

**Stage 2: Scheduled Execution**
n8n Schedule Trigger (every 5 minutes)

**Stage 3: Application Retrieval**
Google Sheets → Retrieve Records → Check Processing Status

**Stage 4: Notifications**
Send Applicant Confirmation + Notify HR

**Stage 5: Candidate Categorisation**
- Entry Level: 0–2 years
- Mid-Level: 3–5 years
- Experienced: 6+ years

**Stage 6: Spreadsheet Updates**
Update Automation Status and Candidate Category in Google Sheets.

**Stage 7: Interview Invitations**
Merge Mid-Level and Experienced Candidates → Send Interview Invitation via Gmail.

Key Features

- Scheduled processing of job application records.
- Integration between Google Forms, Google Sheets, n8n, and Gmail.
- Application status tracking through spreadsheet updates.
- Automated applicant acknowledgement.
- Automated HR notifications.
- Rule-based candidate segmentation by experience.
- Conditional routing of eligible candidates.
- Consolidation of shortlisted candidates through a Merge node.
- Automated interview invitation emails.

Screenshots and Demonstration

Project evidence will be organised in the "screenshots/" directory.

Evidence| Description
n8n Workflow| Complete automation workflow and execution view
Google Form| Applicant data collection interface
Google Sheets| Application records and tracking columns
Gmail Confirmation| Automated application acknowledgement
HR Notification| Automated applicant information sent to HR
Interview Invitation| Automated interview invitation email

Project Walkthrough: https://drive.google.com/file/d/1AmLk5gbmhV7OF3AjKKXKk2uBdn6TWgVc/view?usp=drivesdk

Technical Skills Demonstrated

- Workflow automation using n8n.
- Integration of Google Workspace applications.
- Scheduled workflow execution.
- Data retrieval and spreadsheet updates.
- Conditional logic and rule-based routing.
- Workflow branching and merging.
- Automated email communication.
- Testing and troubleshooting automation workflows.

Challenges and Learning Outcomes

This project provided practical experience in:

- Designing multi-step automation workflows.
- Connecting different applications to achieve a common business objective.
- Managing application processing states using spreadsheet data.
- Implementing conditional routing based on defined business rules.
- Combining multiple workflow branches into a single downstream process.
- Testing workflow execution and reviewing outputs.

Project Status

Completed – Training and Demonstration Project

The workflow was built and tested in a training environment using sample application submissions. It is a demonstration project and has not been presented as a live production recruitment system.

Project Context and Contribution

Developed as part of practical automation training with TS Academy. The project involved designing, configuring, testing, and demonstrating an integrated job application workflow using n8n and Google Workspace tools.

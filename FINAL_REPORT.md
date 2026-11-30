## CSPB3308-FinalProject-Group 3

# Project title: Job Search Tracker

## Team/Product Name: *Prospex*

## Team 3 Members:

| Name | GitHub Username | CU Email |
| --- | --- | --- |
| Matthew Etter | mattetter | maet3017@colorado.edu | 
| Connor Brown | connordbrown | cdb@colorado.edu |
| Leeza Etzenhouser | leezamiranda | leeza.etzenhouser@colorado.edu |
| Dane Neves | danego | Dane.Neves@colorado.edu |

## Project Tracking Software link
[Github](https://github.com/connordbrown/CSPB3308-FinalProject-Group3)

## Project Tracking Software link
 [Trello](https://trello.com/b/6BrC0GcW/3308-team-3)

## Public Hosting Site
https://prospexg3.pythonanywhere.com/

## Final Status Report
### What We Completed
- Working MVP including:
  - User authentication (sign up, log in, log out) with login required on protected pages
  - Dashboard showing the user's job applications, with filtering by status
  - Job tracking: add and edit jobs, set work type (remote, hybrid, in person), and track status through each application stage
  - Company management: including creating a company inline from the job and contact forms (case-insensitive, so duplicates aren't created)
  - Contact management: contacts list, contact details, add, edit, and delete, with optional links to a company and job
  - Profile page with display name and password changes
  - Per-user data isolation: every query is scoped to the logged-in user
- Flask backend with server-rendered Jinja templates and a consistent navigation flow
- SQLite database with a relational schema (users, companies, jobs, contacts) using foreign keys, CHECK constraints, and cascading deletes
- Data access layer (`db.py`) that keeps SQL out of the routes, with input validation and ownership checks
- Automated tests with `unittest`: database access tests on an in-memory database, and page tests using Flask's test client
- Database initialization script with sample data for demos
- Public deployment on PythonAnywhere
- Project presentation slides 

### What we were in the middle of implementing
- Page tests for Jobs pages
- Additional styling
- Overall we were on time and under budget 

### Future plans
- Features
  - Adding jobs via API or link
  - Reminders for follow ups and other tasks
  - To-do lists for each application.
- Styling and layout
  - Additional beautification of site
- Security prior to actual users
  - Move the secret key to an environment variable
  - Rate-limit logins

### Any known problems/bugs
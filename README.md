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

**Scheduled team weekly meeting (30 minutes via Zoom)** Wednesdays 3pm MST

## Vision statement:
 Prospex is the single place to track all of your job applications and connections in order to simplify and organize your job search.

## Motivation:
The job search process is often fragmented and spread out over many different sites and applications. We want to consolidate all of that into one place so the user can better keep track of applications, application status and connections.

## Risks to project completion

 - *Risk #1* : Project creep, having too many features.
   - Mitigation: To be strict about feature set and maintain targeted goals.

- *Risk #2* : No prior experience working with these team members
  - Mitigation: Weekly meetings and frequent communication through group message and Trello.

- *Risk #3* : Problems getting access to job listings APIs
  - Mitigation: Enter job listings manually on MVP. Research web scraping, APIs and data alternatives later

- *Risk #4* : Lack of experience working with tools in project stack may lead to delays.
  - Mitigation: Ensure that we are accounting for the time required to learn new tools when we set goals.

 ## Development method:
  Scrum, with week-long sprints and weekly check-ins.

  - The weekly meetings are 30 minutes on Zoom, following this format: Standup; End-of-Sprint Demonstration; Sprint Retrospective.
  - Scrum-master rotates weekly.
  - Task tracking with Trello: task columns are Product Backlog, Sprint Backlog, In Progress, Done.
  - Git workflow: Each task has its own branch, merged into 'main' through a pull request.

## Project Tracking Software link
 [Trello](https://trello.com/b/6BrC0GcW/3308-team-3)



 ## How to Run the App

 ### Prerequisites:
 - Python 3.10+

 ### Setup Script:
 ``` bash
 git clone git@github.com:connordbrown/CSPB3308-FinalProject-Group3.git
 cd CSPB3308-FinalProject-Group3
 python -m venv venv
 source venv/bin/activate
 pip install -r requirements.txt
 ```

 ### Run Script:
 ```bash
 flask --app app run
 ```

### Run Tests:
```bash
python -m unittest -v
```

### Demo:
- run once prior to running the app
  ```bash
  python init_db.py
  ```

## Final Report / Summary
[Final Report link](FINAL_REPORT.md)


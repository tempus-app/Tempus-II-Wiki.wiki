# 🌵 Team Organization 
## 🧱 Structure 
- 2 Week Sprints
- Meetings
  - Spring Review and Planning biweekly on Sundays
  - Meeting with Client Each Thursday
  - Weekly Checkin in Sunday (Standup) 
## 🧰 Tools
  - Documentation to be held on Github and Confluence
  - Jira to track sprints 
  - Figma to design UI

## 🔨 Roles

| Member Name                                  | Project Manager | UI/UX Designer | QA | Architect | DevOps | Developer |Requirements Manager |
| :------------------------------------------- | :-------------: | :--------------: | :--------: | :-------: | :-----------: | :------------: | :------------: |
| Ovais Azeem |                |                 |    ✔       |     ✔      |     ✔          |       ✔        |
| Hened Saade  |                 |        ✔         |           |           |       ✔        |       ✔        |
| Alexander Choukeir |                 |        ✔         |           |           |   ✔             |       ✔        |
| Ilyas Hassan |   ✔               |                 |     ✔      |           |               |       ✔        | ✔ 
| Zayd Ghazal |                 |                 |     ✔      |     ✔      |       ✔        |       ✔        |   

# 🗺️ Project Outline 

### 💫 Project Description 

Tempus II is a timesheet tracking web application. Resources can submit and track their hours, and projects that require supervisor approval can be tracked as well. Supervisors and Client Representatives must approve timesheets.

This project is built upon the work of a previous team who incorporated features for resources to submit their resumes and go through an approval process.

### 🎯 Objectives
- Create a timesheet system where users can submit their hours and go through an approval process involving their supervisor and client representative
  - Timesheet:
    - Contracted users will submit timesheets that can be used to bill clients
    - Business owners can generate billing and cost reports
    - Supervisors and Client Representatives and approve or reject timesheets 

### Benefit to Customer
  - Able to keep track of their hours worked and be sure they are being adequately billed for their hours worked

### Key things to accomplish
  - Timesheet system to manage timesheets, generate billing and cost reports, approve or reject timesheets
### Criteria for success
  - Application contains all the features listed above


### 🏠 Anticipated Architecture 
Same as previous team:
- Next JS
- Angular
- Domain Driven Design Pattern
- Azure for deployment
- PostgreSQL

### 🔦 Anticipated Risks
 - Calendar feature for the timesheets. We will be using a US calendar to determine which days employees will be advised to take off due to holidays. Implementing this feature will be a challenge


### ⚖️ Legal and social Issues
- Employees should not have access to privileged billing information
- Clients should not have access to information related to other clients
- Employees should not be able to see the timesheets of other employees


### 🛣️ Initial Plan for First Release
- The initial MVP will be released by April 4th which will include the timesheet feature and the approval process
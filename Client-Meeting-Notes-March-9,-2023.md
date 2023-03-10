## 🗓️ Date

March 9th, 2023 at 5:30 PM

## ⏰ Duration

30 minutes

## 😀 Participants

| Member Name  | Is Present |
| :----------- | :--------: |
| Ovais Azeem |        ✔    |
| Hened Saade |     ✔      |
| Alexander Choukeir |     ✔      |
| Ilyas Hassan |     ✔      |
| Zayd Ghazal |     ✔      |

## 📓 Notes from Meeting (Discussion)

<ul>
    <li>Discussing the ER diagram and the various entities associated with it</li>
    <li>Fixed a problem with connecting to the postgres database on azure </li>
     <li>asks questions about the timekeeping and reporting system they are implementing.</li> 
     <li>They ask about whether to use a boolean to track whether a timesheet has been audited or billed, what fields should be included in the billing reports, and whether holidays should be included as a separate entity. </li>
     <li>Client provides answers to these questions, explaining that it's fine to use a boolean for tracking timesheet status, that billing reports should show the time worked by individual consultants across all clients and projects, that clients should only see hours for the consultants assigned to them, and that holidays can be a nice to have feature but not a hard requirement.</li> 
     <li>Talks about software development
     <li>asking whether to refresh or save a document, and client advises them to save it.</li> <li>discuss the progress of the database design and the ER diagram.</li>
     <li>Client asks the team to send them a snapshot of the ER diagram and specifically mentions the need to control cost rate and bill rate for each project. They suggest that these should be part of the project entity rather than the timesheet entity and should be a combination of the project entity and the user entity.</li> 
     <li>The meeting ends with the client clarifying that the same user can work on multiple projects, and each project can have different bill and cost rates.</li>
</li>
</ul>

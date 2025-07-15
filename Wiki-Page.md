#  LocalAid – Community Help Web App

Welcome to the official Wiki for **LocalAid**, a platform designed to connect neighbors by allowing them to post and respond to help requests within their community.

---

##  Project Overview

**LocalAid** is a non-commercial, goodwill-based web application that promotes mutual aid in local neighborhoods. Users can:

- Post help requests (e.g., errands, tutoring, elder support)
- Offer help on existing requests
- View/filter tasks by location and category
- Message/request updates
- Rate each other and leave thank-you notes

---

##  Team Members & Roles

| Name              | Role                     | Contributions                              |
|-------------------|--------------------------|---------------------------------------------|
| Hisham Issa       | Backend Developer        | Flask backend, API routing, GitHub merges   |
| Bryan Akani       | Database Developer       | Posts/Replies schema, integration support   |
| Michelle Williams | GitHub Manager, Database | Users table schema, documentation, logo     |
| Ariful Islam      | Frontend Developer       | HTML/CSS UI, Bootstrap design, feature layout |

---

##  Tech Stack

- **Frontend:** HTML, CSS, Bootstrap 5, JavaScript  
- **Backend:** Python (Flask)  
- **Database:** MySQL  
- **Version Control:** Git + GitHub  
- **Deployment (Planned):** PythonAnywhere or local VM

---

##  Key Features Implemented

- User registration & login database (Michelle)  
- Help request form & community feed (Bryan)  
- Admin/moderation logic (planned)  
- UI responsiveness and design (Ariful)  
- Flask routing & merging (Hisham)  

---

##  Development Status

-  Sprint 1: Static prototype and homepage layout  
-  Sprint 2: DB schema design and partial integration  
-  Sprint 3: Merge issues in progress; frontend/backend features exist but are not fully displaying due to integration bugs  
-  Final sprint will focus on testing, bug resolution, and deployment

---

##  Repository Structure
/templates → HTML files
/static → CSS, images
/database → SQL schemas (users_table.sql, requests_table.sql)
/app.py → Flask backend logic
README.md → Project overview
/wiki → Documentation

---

##  Design Patterns Used

- **Singleton Pattern** for database connection (ensures only one connection instance is created)  
- *(Planned)* MVC pattern for separating concerns

---

##  Contributions

If you're part of the team: push to your branch and submit PRs.  
Others: feel free to fork or submit suggestions via Issues or Pull Requests!

---

##  Contact

Have questions or ideas? Reach out via the GitHub **Issues** tab.
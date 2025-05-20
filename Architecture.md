layered architecture ( routes – controllers – middlewares – database layer)

The code is cleanly organized in layers:

Routes handle HTTP paths

Controllers manage logic

Middleware secures the APIs

Database access is centralized in the config layer
This makes the system scalable, secure, and easy to maintain.

API Endpoints: Grouped into Orphans, Users, Sponsorships, Orphanages, Campaigns, Tasks.

Database Design: Relational with entities such as User, Orphan, Sponsorship, Campaign, VolunteerTask

# Folder Structure:
src/
├── config/          
├── controllers/      
├── middlewares/      
├── routes/           
└── server.js  

Benefits of This Architecture

Separation of Concerns: Easier to maintain and debug

Scalability: Easily add features or services

Security: Role-based control and centralized auth

Testability: Layers are independently testable
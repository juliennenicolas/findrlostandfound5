Findr — Web-Based Lost-and-Found Management System with Database Connectivity for Educational Institutions
Group 5

Name
Role in this submission
Torre
Introduction & ERD / database design
Melchor
Problem identification & proposed solution
Nicolas
Target users, system scope & file maintenance
Pintac
SQL scripts, sample data & closing
Edit the table above to match your actual group members and roles before submitting.
About this submission
This is the front-end prototype for our proposed capstone project, a web-based system that helps schools record, search, claim, and manage lost-and-found items through a centralized MySQL database instead of paper logbooks and word-of-mouth.

The prototype is a static HTML/CSS/JavaScript site that demonstrates the look, navigation, and intended user flow of the final application. It is not connected to a real database — forms and buttons simulate what the finished system will do (e.g. login "succeeds" for any input, the records table filters a hard-coded list, the report generator randomizes sample numbers).

Pages included
Marketing / informational pages

index.html — Homepage with hero section, system overview, and feature highlights
about.html — Background, mission & vision, objectives, and team
features.html — Major features, file maintenance functions, and target users
contact.html — Contact details, demo contact form, and social links
Sample system mock-up pages

login.html — Login with role tabs (Student / Staff / Admin)
register.html — Registration form
dashboard.html — Staff dashboard with stats, weekly chart, and activity feed
records.html — Records management table with search & status filter
reports.html — Report generation with charts and report history
profile.html — User profile with an edit-mode toggle
File structure
lostfound-website/
├── index.html
├── about.html
├── features.html
├── contact.html
├── login.html
├── register.html
├── dashboard.html
├── records.html
├── reports.html
├── profile.html
├── style.css
├── script.js
└── README.md
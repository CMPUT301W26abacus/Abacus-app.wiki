# Welcome to the Abacus wiki 🧮

### Overview
Event Lottery System Application
A simple, attractive, and easy-to-use Android application that allows people to fairly sign up for popular community centre events using a lottery system, accommodating those with work, disability, or other limitations.

[Problem Description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)

## Team Members:
| Name: | CCID |
|-------|------|
| Dyna Dagman | dagman |
| Farhan Naim | fnaim |
| Summayah Javed | summayah |
| Himesh Sharma | himesh |
| Erika Jimenez Gonzalez | edjimen1 |
| Kaylee Crocker | kvcrocker |

## Deliverables

### Project Part 2
* [Product Backlog](https://github.com/CMPUT301W26abacus/Abacus-app/wiki/Product-Backlog)
* [User Interface Mockups ➡ Storyboard](https://github.com/CMPUT301W26abacus/Abacus-app/wiki/User-Interface-Mockups-and-Storyboard-Sequences)
* [Object-Oriented Analysis](https://github.com/CMPUT301W26abacus/Abacus-app/wiki/CRC-Cards)

## Project Milestones
Will be updated as we go,
### Part 1
* [team.txt](https://github.com/CMPUT301W26abacus/Abacus-app/blob/main/doc/team.txt)
### Part 2 "Preparation" - [description](https://ualberta-cmput301.github.io/projects/project_part2.html)

* Product Backlog - lists all user stores
* Addressing Feedback
* Kanban board - tracks user stories in progress
* Storyboard - diagram app layout
* CRC Cards - CRC cards for user stores
### Part 3 "Half-Way Checkpoint" - [description](https://ualberta-cmput301.github.io/projects/project_part3.html)
*
### Part 4 "Final Checkpoint" - [description](https://ualberta-cmput301.github.io/projects/project_part4.html)
*

## Team Work Distribution 
Dyna - Architecture & Firebase Foundation (Lead/Integrator)
* Define Firestore collections + security rules (roles: entrant, organiser, admin)
* Authentication approach (device-based) and shared repositories/services
* Set up navigation, common UI components, and app theme
* User stories: US 01.07.01, 01.02.01-04

Summayah - Entrant: Browse & Event Details
* Event list screen (filters, availability)
* Event details screen (poster, times, capacity, registration window)
* "Join/Leave waiting list" UI hooks
* User stories: US 01.01.01-04, 01.05.04-05

Erika - QR Code Scanning Flow & Admin Tools
* QR scanner (ZXing / ML Kit) and deep link to Event Details
* Handle invalid/expired codes
* One-tap join waiting list from QR result
* User stories: US 01.06.01-02, 01.01.01 (QR), 02.01.01, 03.01.01-07.01

Kaylee - Lottery / Pooling System (Core Logic)
* Random selection algorithm (draw winners, replacements)
* State transitions: waiting → invited → accepted/declined → cancelled
* Ensure fairness rules are documented and testable
* User stories: US 01.05.01-05, 02.05.02-03

Himesh - Organizer Tools
* Create/edit event (registration period, capacity, optional limit)
* Upload/update poster image (Firebase Storage)
* View entrants, choose N winners, draw replacement, export CSV
* User stories: US 02.01.04, 02.02.01-03, 02.03.01, 02.04.01-02, 02.06.01-05

Farhan - Notifications & Check-in
* Push notifications (win/lose, invites, broadcast messages)
* Real-time check-in status updates for attendees
* Opt-out preferences and notification logs
* User stories: US 01.04.01-03, 02.05.01, 02.07.01-03, 03.08.01

Work Balance Guidelines:
* Each person delivers at least: 1–2 screens (UI), 1 service layer feature (Firebase read/write), 1 set of tests or documented acceptance criteria
* Lead/Integrator gets fewer screens to compensate for integration/merge support

## Questions for TA
* (Resolved: Yes its ok)Summayah: Do we have to add screenshots of each user story underneath the table too or just having them linked is enough (we can add a note that's like "click the user story code to see the acceptance criteria etc in detail")? 
* Erika: With the way we decided to divide our tasks, is it likely best to make each person responsible for their own UI mockups and Storyboard Sequences, Product Backlog, and Object Oriented Analysis?

## Ai tools such as Figma Ai where used to generate the screens 


![LocateMD](https://github.com/yujiatay/LocateMD/blob/master/assets/logo_raster_300x59.png)

Proposed level of achievement: **Apollo 11**

## Motivation

All of us have had experiences of falling ill and ended up **waiting for hours** at the clinic to consult the doctor. In most cases, the clinics adopt a primitive method of **calling out our names** when it's our turn. We find the entire experience unbearable as we **waste** precious time that could be better spent resting at home.

## Aim

**Think Chope but for clinics.** Through this app, we aim to revolutionize the way we interact with clinics.

## User Stories

1. As a patient who just fell ill, I want to be able to **book impromptu visits** to my doctor so that I don't have to wait in person for hours when I'm already feeling miserable.
2. As a patient who has a long-term condition, I want to be able to book appointments **in advance** with my doctor.

![User story](https://github.com/yujiatay/LocateMD/blob/master/assets/user_story_flowchart.jpg)

## How are we different?

> Our closest competitor is Health Buddy by SingHealth. However, there are some crucial differences between us and them.
> Their app only targets hospitals and clinics under their organisation whereas we are targeting all clinics without discrimination. The standard queueing system our app provides across different clinics will help to give users a better idea of the healthcare options beyond the SingHealth group.

Our closest competitors are HealthHub SG by Health Promotion Board and Health Buddy by SingHealth.
Looking through the reviews of both apps, you can see that these are their largest flaws:
1. Poor reliability and connectivity with SingPass authentication
2. Troublesome interface for booking of appointments
3. Only caters to public hospitals and polyclinics

We seek to surpass these competitors with an app that provides users with the full range of clinics around Singapore, with a fuss-free and intuitive interface for booking of appointments.



## Scope and Design

A **mobile app** serves as the interface for patients to schedule their visits to the doctor seamlessly. Patients will be able to monitor their waiting time in real time on the app and receive notifications when it is almost their turn. 

A **webapp** is used by clinics to manage their appointments and patients. 

A **backend server** to handle server-side logic such as queueing, notifications and database management.

![Software Architecture Diagram](https://github.com/yujiatay/LocateMD/blob/master/assets/software_architecture_diagram.png)

## Timeline

Features to be completed by end-June:

1. Frontend apps
    - React Native mobile app for patients:
        - [ ] Schedule impromptu visits
        - [ ] Find nearby clinics
        - [ ] Book appointments in advance
    - React webapp for clinics:
        - [ ] Manage appointments and patients (Views: Table, Calendar)

2. Backend server and database
    - [ ] User management system
    - [ ] Backend logic for queueing and appointment booking 
    - [ ] Issue SMS notifications
    - [ ] Configure database schemas

Features to be completed by mid-July:

- [ ] Consideration of more complex factors during appointment scheduling such as number of doctors available and their individual working hours
- [ ] Chat system between doctor and patient for follow-ups
- [ ] Navigation to clinic with estimated travel time

## Project log

| S\N | Task | Date | YuJia (hrs) | John (hrs) | Remarks |
| - | -------- | ------- | - | - | - |
| 1 | Liftoff Day 1 | 14 May | 8 | 8 |   |
| 2 | Liftoff Day 2 | 15 May | 8 | 8 |   |
| 3 | Team Meeting & Initial Planning | 16 May | 2 | 2 | <ol><li> Developed the project idea and determined technologies required </li><li> Discussed implementation details and features </li></ol> | 
| 4 | Team Meeting: Change of project idea | 21 May | 3 | 3 | After much deliberation, we felt that the market for project management tools is already saturated. Hence we decided to embark on a new idea. |
| 5 | Team Discussion: Implementation details and initial project structure | 26 May | 2 | 2 | <ol><li>Discussed in-depth about our project idea and decided to develop a webapp together with a backend to handle logic</li><li>Defined MVP features that is crucial to usability and appeal</li></ol> |
| 6 | Milestone 1 Report and more discussion about implementation details | 1 Jun | 4 | 4 | <ol><li>John designed the logo and organised our thoughts into a software architecture diagram. He also structured our database schemas with appointment scheduling in mind as it is critical for our queueing system. </li><li>Yu Jia came up with the user story flowchart diagram to show how our app aims to solve the core problem regarding waiting times. He also explored various frameworks and decided to choose React as we required hybrid development.</li></ol> Together, we wrote the rest of the report. |  

| Total hours | Yu Jia | John |
| ----------- | ------ | ---- |
| 54 | 27 | 27 |

***

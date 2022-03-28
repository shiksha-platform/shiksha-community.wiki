# Details

## A. Updating attendance for other entities

### 1. Add Attendance

As a teacher, I select a class / period. I mark attendance for the students belonging to the class / period for a particular time period and save it so that I can record the presence / absence of my students at a regular frequency.

#### User Stories

* User clicks on ‘My Classes’ on the home screen and then selects the allocated class in which the entities are to be marked. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=772%3A14936), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=772%3A15578))

* User can click on ‘Timetable’ on 'My Classes' screen to select an allocated class period in which the entities are to be marked. (Links to be updated)

* User views the summary of the class / period and clicks on 'Mark Attendance'. ([Link 1 - Class details](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=772%3A15905), [Link 2 - Class Period Details](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1999%3A46010))
 
* User views a list of entities with their details in a particular order (eg: alphabetically) for whom attendance is to be updated. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1098%3A11314))

* User views the past attendance of each entity while marking attendance, horizontally scrollable till a particular period. 

* User updates the status of the entity by clicking on edit and tapping on the circles (eg: Present / Absent / Unmarked) for the enabled time period or slot at a particular frequency. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1123%3A10710))

* On the screen, user should be able to one-click mark attendance for all entities. Single click leads to switching between three states - Present, Absent & Unmarked. Long press opens a drawer with these three states to be marked.

* User can also search the name of the student in the attendance register to update attendance for particular entities.

* User clicks on each student to view or edit the details. If the teacher clicks on 'See More', a detailed view of Student Details appears.

* After marking attendance for some / all entities, the user clicks on ‘Submit' to save the marked attendance. Marked attendance will be submitted automatically at the set time ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1123%3A10710))

* User can also click on 'Mark All Present' to mark all entities in the selected group / sub-group at once. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1123%3A10710))

#### Corner cases

* Other teachers in a school can mark and edit attendance for other groups /  classes / periods that they are not allocated for a particular day / slot. They can click on 'Choose another class' on 'My classes' screen to choose any other class in the school. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=772%3A15578), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=772%3A15011))

* In case there is a missing detail for a particular entity, it should appear as 'Not entered' in the student list / attendance register

* If there is no past attendance, the horizontal scroll is disabled

* If the attendance is not complete till cutoff time, incomplete attendance should be submitted with unmarked students labelled as ‘Not Marked’ for that date

#### Admin functionality (configs)

* State Admin - Can configure the student data

* School Admin (w State Admin approval) - Can configure the student data

* School Admin - Can configure the allocation of groups and sub-groups (classes & subjects) to a set of users (teachers) - timetable

* School Admin - Can configure the creation & allocation of new groups 

* State Admin - Can configure the frequency at which attendance is to be taken (twice a day, once a day, weekly, monthly, in case of subject - once per subject)

* State Admin - Can configure the time period for which attendance is to be enabled (holiday calendar)

* School Admin (w State Admin approval) - Can configure the time period for which attendance is to be enabled (holiday calendar)

* State Admin - Can configure the level at which the attendance is to be taken for an entity (class or subject level for students, camp level for remedial lessons)

* School Admin - Can configure the order in which the entities should appear on the attendance screen (According to roll number , Alphabetically)

* State Admin - Can configure the types of statuses that can be updated while marking attendance

* School Admin - Can configure the entity details that are visible on the attendance screen

* State Admin - Can configure the default period for which past attendance is visible on the main attendance screen

* State Admin - Can configure the maximum period for which past attendance is visible and can be scrolled from the main attendance screen

* State Admin - Can configure the submission cutoff time at which all attendance entries for a particular time period are submitted


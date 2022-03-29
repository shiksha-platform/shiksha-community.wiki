# Details of Use Cases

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

***

### 2. Edit Attendance

As a teacher, I can edit the marked attendance in the past so that I can maintain an updated record of my students’ attendance.

#### User Stories

* Post marking attendance, the user edits attendance (if enabled by the admin) through the same flow as marking attendance.

* If enabled by admin, the user can also edit attendance marked in the past by navigating to that particular record that needs to be changed. The attendance is re-submitted and the reports are also updated accordingly.

#### Corner Cases

* The user will only be able to edit the attendance for that day till the submission time

#### Admin functionalities

* State Admin - Can configure if the past attendance can be edited by the user

***

### 3. View emoticons

As a teacher, I can view emoticons against each student based on their past attendance patterns so that I can have one look and know the performance of each child in terms of attendance.

#### User Stories

* While marking attendance of other entities, the user sees emoticons against the entities based on past attendance pattern ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1098%3A11314))

* User clicks on these emoticons to see what they stand for (including the logic)

#### Corner Cases

* There is no emoticon, if there is no account of past attendance for a particular entity

#### Admin functionalities

* State Admin - Can configure the emoticon logic at any time period for users to get a visual preview of good - bad performers

***

### 4. Summary Reports

As a teacher, I can view summary reports so that I can make quick decisions regarding students' attendance in my class.

#### User Stories

* Post clicking on 'Submit' after marking attendance, the user views brief insights on overall attendance of the class on that day ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=767%3A8345))

* Post viewing insights, the user can choose to view the full summary report for more data points.

* Once attendance is submitted, the user downloads / shares a one-page summary report in .pdf & .jpeg formats.

#### Corner Cases

* If there is no storage space in the user’s phone to download the reports, the user is notified to clear up some storage space

* If the attendance is edited by the user, the report is generated again according to the latest entries

#### Admin functionalities

* State Admin - Can configure the different formats in which the reports can be available

* State Admin - Can configure the actions that can be taken on the available reports

* State Admin - Can configure the addition / removal and visibility of the reports to different users

* State Admin - Can configure the data points to be visible in the reports generated

***

### 5. Aggregated Reports

As a teacher, I can view, share, compare and download aggregated reports on student attendance so that I can always refer to any past attendance data.

#### User Stories

* User clicks on 'See Full Report' post viewing the one-page summary report ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=767%3A8345))

* User views the detailed report for that day with several other parameters regarding student attendance ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=761%3A4584))

* User can share / download / compare the report.

* If the user clicks on ‘Compare Report’, the user can choose what / who to compare the report with. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1211%3A11757))

* User then views the comparison along with the original report. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=761%3A3925))

* In order to look at aggregated reports, the user can also choose 'Reports' from attendance screen. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1123%3A10710))

* User chooses the class for which the report needs to be viewed. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=761%3A2951))

* When the user chooses a particular class, the summary report opens up within the accordion. The user can also select the type of report - Daily, Weekly or Monthly. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=761%3A3494), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=761%3A3637), [Link 3](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=761%3A3781))

* The user can choose to view the full report. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=761%3A4584))

#### Corner Cases

* If there is no storage space in the user’s phone to download the reports, the user is notified to clear up some storage space

* If the past attendance (if enabled by admin) is edited by the user, the reports for that day and month are generated again according to the latest entries

#### Admin functionalities

* State Admin - Can configure the different formats in which the reports can be available

* State Admin - Can configure the actions that can be taken on the available reports

* State Admin - Can configure the addition / removal and visibility of the reports to different users

* State Admin - Can configure the data points to be visible in the reports generated

***

### 6. Trigger Attendance Notifications

As a teacher, I can send messages to parents regarding student attendance so that I can communicate with the parents regarding their child’s attendance. Automated notifications are also triggered for student attendance.

#### User Stories

* Post marking attendance, the user clicks on 'Send Message' on the summary report screen ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=851%3A2838))

* User selects the students from the list who the message is to be sent to for the logic that appears at the top (set by the admin). User can also view the template for the particular logic for which the message is being sent. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=851%3A2418))

* Automated notifications are sent to a set of entities through the available communication services based on a configurable logic

#### Corner Cases

* If there is no available communication service, the option to trigger notification is disabled.

* If the attendance can be taken multiple times within a day (configured by the state), the option to trigger notifications should appear at the end of each session.

#### Admin functionalities

* State Admin - Can configure the logic for user-triggered notifications

* State Admin - Can configure the types of communication services (eg: SMS / WhatsApp / Telegram) available for triggering notifications

* State Admin - Can configure different logics and entities for automated notifications

***

### 7. View Message Status / History

As a teacher, I can see the status of the message sent so that I can always check if the notifications have been received by my students’ parents.

#### User Stories

* While marking attendance, the user sees if a message (triggered by the user & automated) was sent to a student ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=851%3A2653), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1098%3A10677))

* User clicks on the icons to view the exact message that was shared with the student. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=851%3A2734))

* To view a summary of all the messages sent to a particular student, the user clicks on a particular student from 'Class Details' and views the student details. The user clicks on 'Message History' to view a trail of all messages shared in the past. The user can also toggle between day, week and month view of the same. On the month view, the user can click on any icon to view the messages shared on that particular day.  ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=772%3A15905), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1149%3A15328), [Link 3](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1149%3A14907), [Link 4](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1149%3A14995), [Link 5 - Month View](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1149%3A14701))

* The user can click on any message to resend the same. In case the message was successful, the user can resend the same. If it was unsuccessful, the user can retry sending the same. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1149%3A15113), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1149%3A15220))

#### Corner Cases
* If no notification has been sent, this option to see notification status is disabled

#### Admin Functionalities

* State Admin - Can configure the view access of message history (manual or triggered)

***

## B. Updating attendance for self

### 1. Add Attendance

As a user (teacher / mentor / monitor),  I am able to mark my location-tagged presence / absence so that I have a complete record of my attendance.

#### User Stories

* The user clicks on the profile icon on the home screen and chooses to mark present, absent or on special duty for the enabled time slot. If the user selects 'On Special Duty', the user chooses the exact duty. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A13066), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A13219), [Link 3 - Present Selected](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1204%3A12261), [Link 4 - Absent Selected](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1204%3A12440), [Link 5 - Special Duty Selected](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1205%3A11751), [Link 6 - Options for Special Duty](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1205%3A12036))

* If the user chooses ‘Present / On Special Duty’, he / she tags his / her location and uploads image (dependent on admin configurations). ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1205%3A12215), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A12073), [Link 3](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A12091), [Link 4](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A12158))

* Once the attendance is marked, there is a tick that appears on the profile icon. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A13392))

* If no attendance is marked by the user, ‘Unmarked’ is sent at the time of submission

* The attendance for the day can be edited by the user till it has been submitted 

* Attendance is automatically submitted to the state at the set cutoff time. Unmarked attendance is submitted as ‘Unmarked’ at the submission time

#### Corner Cases

* The option to mark attendance should be disabled on holidays

* If the user doesn’t consent for location access to the application, it gives an alert to the user that attendance can’t be marked if location isn’t allowed (in case the admin has enabled capturing locations)

* If the user doesn’t consent for camera access to the application, it gives an alert to the user that attendance can’t be marked if camera access isn’t allowed (in case the admin has enabled capturing images)

#### Admin functionality (configs)

* State Admin - Can configure the user data

* School Admin (w State Admin approval) - Can configure the user data

* State Admin - Can configure the time period for which attendance is to be enabled (holiday calendar)

* School Admin (w State Admin approval) - Can configure the time period for which attendance is to be enabled (holiday calendar)

* State Admin - Can configure the frequency at which attendance is to be taken (twice a day, once a day etc.)

* State Admin - Can configure if location needs to be captured

* State Admin - Can configure the geo-coordinates for the users

* State Admin - Can configure if image needs to be captured

* State Admin - Can configure the types of leaves available for the teacher to mark

* State Admin - Can configure the actions to be taken on leave marked by user

* State Admin - Can configure the time at which the attendance is to be submitted

* School Admin - Can edit the user’s attendance (in case a user was absent and had marked present)

* State Admin - Can configure the logic for the case where marked location doesn’t match with the geo-coordinates

****

### 2. View Reports

As a user (teacher / mentor / monitor),  I view / share / download my attendance report so that I can have a look at my attendance performance to analyse the same.

#### User Stories

* User clicks on the profile icon and clicks on 'Go to Profile'. User then chooses 'Attendance Report' and views a detailed report. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A13219), [Link 2](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A13474), [Link 3](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A12314))

* User selects a particular day from the report and views the details of the attendance for that day. ([Link 1](https://www.figma.com/file/oFy6JKC4V0v1t26ZedMLd4/Shiksha-App-Dev-file?node-id=1150%3A16257))

#### Corner cases

* If there is no storage space in the user’s phone to download the reports, the user is notified to clear up some storage space

#### Admin functionality (configs)

* State Admin - Can configure the addition / removal and visibility of the reports to different users

* State Admin - Can configure the different formats in which the reports can be available

* State Admin - Can configure the actions that can be taken on the available reports

* State Admin - Can configure the data points to be visible in the reports generated

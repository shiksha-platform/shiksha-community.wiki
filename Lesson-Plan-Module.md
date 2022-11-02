 
</p>
<p>
<strong>Table of Contents</strong>
</p>
<h1>
    </h1>


<h1><strong>Vision</strong></h1>


<p>
The vision of the ‘My Teaching’ module is to enable the user (teacher / mentor) in the school education system to <strong>create, view and share</strong> teaching-learning material (chapter-wise lesson plans for teachers, question repositories & worksheets for all chapters / competencies, chapter / competency-based educational content videos for students) in order to enhance the learning journey of students in a classroom.
</p>
<p>
Some recommendations features will also be incorporated (based on inter and intra-module dependencies) like sharing content videos / worksheets with students who are absent in school on a particular day, recommendation of content videos / worksheets based on the lesson plan used by the teacher on that day, recommendation of content videos / worksheets based on the student performance in assessments etc.
</p>
<p>
This module should surface at 2 places in the main teacher app container - My Classes & My Teaching Material.
</p>
<h1><strong>Scope</strong></h1>


<p>
The scope of ‘My Teaching’ module in the current version is to enable the user (teacher / mentor) in the school education system to <strong>view and share</strong> teaching-learning material (chapter-wise lesson plans for teachers, question repositories & worksheets for all chapters / competencies, chapter / competency-based educational content videos for students) in order to enhance the learning journey of students in a classroom. 
</p>
<p>
Following recommendations features will be incorporated as default in this version, which can be further configured by the state admin:
</p>
<ol>

<li>Recommendation of content videos / worksheets based on student performance in assessments

<li>Recommendation of content videos / worksheets based on upcoming state assessments curriculum

<li>Recommendation of FLN-focussed (based on grade & competencies) content videos / worksheets
</li>
</ol>
<p>
The following document details the design of the core features for using teaching material, like lesson plans, worksheets, and educational videos with students with an example of how these are implemented for the use case of a teacher to use these in a classroom and of the mentor to refer to these in order to suggest to the teacher during mentoring sessions. 
</p>
<h1><strong>Overview of Use Cases</strong></h1>


<ol>

<li>Viewing & Sharing Lesson Plans 
<h4>
    <strong>Value Proposition / Vision</strong></h4>


<p>

    The vision of the ‘lesson plan’ feature is to enable entities (teacher / mentor) in the education ecosystem to view, create, download and share lesson plans for all grades, subjects, chapters and competencies from various sources. 
</p>
<p>

    Today, lesson plans are either provided to the teacher centrally by the state government, or the teachers are supposed to create these on their own. A lesson plan generally consists of some objectives for a particular class period, including the competencies that the teacher will be covering along with the ways & process of teaching. He / She also mentions the resources or teaching-learning material (Charts, etc.) that will be used to teach the competencies. Lastly, homework to be given to the students is also mentioned for that period. These lesson plans are typically created one day before the class by the teacher and are used during teaching. 
</p>
<p>

    With this module, the teachers will be able to view a repository of lesson plans, filterable by grade, subject, competency etc. and use / share the same. The teacher will also be able to create and upload her own lesson plans which will be visible to other teachers on the application.
</p>
<h4>
    <strong>User Personas</strong></h4>


<ol>

<li><strong>State Admin - </strong>An entity who would engage on the platform for creation and updation of centralized lesson plans <strong>as per a set schema</strong> based on the state board curriculum as well as addition of other sources from where the lesson plans can be populated

<li><strong>Teachers / Mentors</strong> - An entity who would engage in creating new and viewing / sharing existing lesson plans for usage during classroom teaching
<h4>
    <strong>Scope</strong></h4>


<p>

    The scope of the ‘lesson plan’ feature in current version is limited to enable entities (teacher / mentor) in the education ecosystem to view, download and share lesson plans for all grades, subjects, chapters and competencies from a centralized source (state admin).
</p>
<h4>
    <strong>Features in this version</strong></h4>

 
<ol>
 
<li><strong>View Lesson Plans:</strong> As a user (teacher / mentor), I view a list of lesson plans (machine-readable) which I can filter by grade, subject, topic, chapter, competency, time period or any particular keyword. I can then select a particular lesson plan and view it so that I can use the same in my classroom while teaching.  I can also select multiple lesson plans from the list so that I can download / share multiple lesson plans at one go.
 
<li><strong>Download / Share Lesson Plans</strong>: As a user (teacher / mentor), I can download the selected lesson plan(s) as formats like PDF so that I can use it offline at any time and / or share the same through different channels of communication like SMS, WhatsApp, Telegram, Mail etc so that I can share some lesson plans with other teachers.
</li> 
</ol>

<li>Viewing & Sharing Educational Content Videos
<h4>
    <strong>Value Proposition / Vision</strong></h4>


<p>

    The vision of the ‘educational content videos’ feature is to enable entities (teacher / mentor) in the education ecosystem to view, preview, create, and share educational content videos with students for all grades, subjects, chapters and competencies from various sources. 
</p>
<p>

    In the past, content videos were not shared with the students, because of unavailability of the same with the teacher. This was recently incorporated in DIKSHA (as a repository of educational content videos) at the national level and in E-Samwad (a teacher-facing application to share these content videos with students) at a state level (Himachal Pradesh). These content videos are generally chapter-wise animated videos which can be shared by the teacher either for revision purposes or if the student was absent on a particular day. Multiple sources can be leveraged for these videos like DIKSHA, Khan Academy, Byju’s etc.
</p>
<p>

    With this module, the teachers will be able to view a repository of content videos, filterable by grade, subject, competency etc. and preview / share the same. The teacher will also be able to create and upload her own content videos which will be visible to other teachers on the application.
</p>
<h4>
    <strong>User Personas</strong></h4>


<ol>

<li><strong>State Admin - </strong>An entity who would engage on the platform for sourcing and tagging of content videos based on the state board curriculum 

<li><strong>Teachers / Mentors</strong> - An entity who would engage in creating new and viewing / sharing existing content videos with her students

<li><strong>Parent </strong>- An entity who would engage in looking for specific videos for his/her kids

<li><strong>Student</strong> - An entity who would engage in looking for specific videos for self
<h4>
    <strong>Scope</strong></h4>


<p>

    The scope of the ‘content video’ feature in current version is limited to enable entities (teacher / mentor) in the education ecosystem to view, preview and share content videos with students for all grades, subjects, chapters and competencies from various sources (configurable by state admin). The teacher would also be able to view some recommended content videos based on some inter and intra-module parameters, as detailed out in the feature.
</p>
<h4>
    <strong>Features in this version</strong></h4>

 
<ol>
 
<li><strong>View / Preview Student Content Videos:</strong> As a user (teacher / mentor),  I view a list of student content videos (from various sources like DIKSHA, Khan Academy etc.) which I can filter by grade, subject, topic, chapter, competency, time period, difficulty level or language. I can then select a particular video and preview it in a player. I can also select multiple videos from the list of videos.
 
<li><strong>Share Student Content Videos: </strong>As a user (teacher / mentor),  I can share a particular video after preview or a set of videos (by selecting from the list of videos) through different channels of communication like SMS, WhatsApp, Telegram, Mail etc.
 
<li><strong>View / Share Recommended Content Videos: </strong>As a user (teacher / mentor),  I can view / share recommended videos (based on parameters like viewing recommendations based on average class performance in a particular chapter / competency, upcoming state assessment on a fixed curriculum & FLN-focussed competencies). 
</li> 
</ol>
</li> 
</ol>
</li> 
</ol>
</li> 
</ol>
<h1><strong>Use Case Details</strong></h1>


<ol>

<li>Viewing & Sharing Lesson Plans 
<ol>
 
<li><strong>View Lesson Plans</strong>
<p>

    As a user (teacher / mentor), I view a list of lesson plans (machine-readable PDFs) which I can filter by grade, subject, topic, chapter, competency, time period or any particular keyword. I can then select a particular lesson plan and view it in a PDF Format so that I can use the same in my classroom while teaching.  I can also select multiple lesson plans from the list so that I can download / share multiple lesson plans at one go.
</p>
<p>

    <strong>User Stories</strong>
</p>
<ol>

<li>User clicks on ‘My Teaching’ on the home screen and views ‘Teaching Material’ & ‘Schedule’ (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/785ce479-2d1d-4cd6-87ad-277a0f78136c">Link</a>)

<li>Under ‘Schedule’, the teacher views a series of class periods planned for the day / week / month and the attached lesson plans for the same. There is a tick, in case a lesson plan is attached and a TBD in case a lesson plan is not attached. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/22abe69a-b3f3-48df-b54c-034a9ff33f94">Link</a>)

<li>If a lesson plan is attached, the teacher clicks on the class period and views the attached lesson plan. <em>The option to add it to the class period, as shown in the interaction design, doesn’t appear in this screen. </em> (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/6e540748-9226-4e1c-8d9f-c78f3ece4e19">Link</a>) 

<li>If a lesson plan is not attached, the teacher chooses if she wishes to attach a lesson plan to the class period. If yes, she goes to the ‘list of chapters’ screen. 

<li>Under ‘Teaching Material’, a list of classes appears which the teacher is allocated. The teacher can also choose another class, similar to the ‘My Classes’ flow. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/785ce479-2d1d-4cd6-87ad-277a0f78136c">Link</a>)

<li>Now, when the teacher chooses a class and goes on ‘Lesson plan’, the planned timetable for that particular day and time appears at the top (either the teacher could have chosen to use this lesson plan for this time or the admin would have sequenced it). Below this card, the related lesson plans (belonging to the same chapter) appear. The information on the lesson plan card consists of the title, description, list of competencies / learning outcomes covered & rating. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/c4c5faae-ad5b-4058-9c7b-63d6a9e88c19">Link</a>)

<li>If there is a suggestion / recommendation for the teacher, it appears as another card at the top, it shows the suggestion as well as the reasoning behind it. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/19a576cc-9bb3-4286-b266-b48af626b457">Link</a>, <a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/caf66a52-7473-4244-b9ee-fa4d67cfc31c">Link</a>)

<li>The teacher can also choose to explore more lesson plans from the main screen. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/19a576cc-9bb3-4286-b266-b48af626b457">Link</a>)

<li>When the teacher clicks on explore lesson plans, the list of chapters opens up. The list can be sorted acc. to topics, competencies, sources as well. Each chapter / topic / competency / source is an accordion, under which there are multiple lesson plans available. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/16f195de-a255-49af-ad69-b8056c777fc1">Link</a>, <a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/16f195de-a255-49af-ad69-b8056c777fc1">Link</a>, <a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/56fa3613-8dfc-4fd7-8300-f4e31c4cb283">Link</a>)

<li>The teacher can also search the lesson plans through keyword or some specific filters (Grade, Subject, Topic, Chapter, Competency / Learning Outcome, Time Period, Source or any particular keyword) (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/b9187b78-2b2a-4a78-b192-01cb32a83500">Link</a>, <a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/b2729a8f-45b3-4b84-a4b4-5215d841a7b7">Link</a>)

<li>If the teacher clicks on a lesson plan card, the lesson plan opens up as different sections / accordions. These sections are Objective, List of Competencies, Teaching Method, Homework for Students, Teaching-Learning Material for Teachers (Media, Videos etc.), Videos for Students. The accordions will be open when the teacher clicks on the lesson plan (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/6e540748-9226-4e1c-8d9f-c78f3ece4e19">Link</a>) 

<li>The teacher can also view the metadata of the lesson plan, including Title, Description, Source, Ratings / Comments / Usage, Tags (attributes) - Time Period (Length), Media Formats, Tags (content) - Topic, Subject, Grade, Chapter, Competency / Learning Period (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/6e540748-9226-4e1c-8d9f-c78f3ece4e19">Link</a>)

<li>The teacher can also add the lesson plan to a particular class period in the time table by clicking on ‘Add to my Class Period’. The teacher can choose the class period in which the lesson plan can be added. A tick appears on the time table, showcasing that the lesson plan has been added for the class period. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/6e540748-9226-4e1c-8d9f-c78f3ece4e19">Link</a>, <a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/cb5c4182-534e-4f45-9d2c-feea72dc9ccf">Link</a>)

<li>In case a lesson plan is already present in a class period, the teacher can choose to replace the existing lesson plan by previewing the same. (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/6baf59c1-dbf3-4e2b-9a82-066656d0e4aa">Link</a>, <a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/8f87ef40-80bc-43c6-b1cc-24d9ecfd45e3">Link</a>)
<p>

    <strong>Corner Cases</strong>
</p>
<ol>

<li>If no lesson plans have been uploaded, the user should see ‘No lesson plans available’
<p>

    <strong>Admin functionality (configs)</strong>
</p>

<table>
  <tr>
   <td>
</li>
</ol>
</li>
</ol>
</li>
</ol>
</li>
</ol>
   </td>
   <td><strong>Admin Type</strong>
   </td>
   <td><strong>Functionality</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>State Admin
   </td>
   <td>Can configure the template for the lesson plan
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>State Admin
   </td>
   <td>Can configure the lessons plans visible to the users as well as the schedule
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>State Admin
   </td>
   <td>Can configure the filters that will be applicable to the lesson plans
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>State Admin
   </td>
   <td>Can tag the lesson plans to all the applicable filters
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>State Admin
   </td>
   <td>Can configure master topics, chapters, and competencies
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>State Admin
   </td>
   <td>Can configure the sources from which these lesson plans should appear
   </td>
  </tr>
</table>

 
<ol>
 
<li><strong>Download / Share Lesson Plans</strong>
<p>

    As a user (teacher / mentor), I can download the selected lesson plan(s) as PDF so that I can use it offline at any time and / or share the same through different channels of communication like SMS, WhatsApp, Telegram, Mail etc so that I can share some lesson plans with other teachers.
</p>
<p>

    <strong>User Stories</strong>
</p>
<ol>

<li>The user clicks on the share icon on an individual lesson plan and chooses out of the following options - Share a link, Save as File (PDF), Share as PDF. The user can find the saved file in the Downloads folder. If the user shares the link / PDF, the OS options come up like sharing through different channels of communication like SMS, WhatsApp, Telegram, Mail etc

<li>If the user has selected multiple lesson plans from the list, the user can download the lesson plans as PDF or share all of them with other people through different channels of communication like SMS, WhatsApp, Telegram, Mail etc
<p>

    <strong>Corner Cases</strong>
</p>
<ol>

<li>If there is no storage space in the user’s phone while downloading the lesson plan, an alert appears ‘ Please clear up some storage space in order to download the PDF’.
<p>

    <strong>Admin functionalities</strong>
</p>
</li>
</ol>
</li>
</ol>
</li>
</ol>

<table>
  <tr>
   <td>
   </td>
   <td><strong>Admin Type</strong>
   </td>
   <td><strong>Functionality</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>State Admin
   </td>
   <td>Can configure if the users can download the lesson plans
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>State Admin
   </td>
   <td>Can configure if the users can share the lesson plans
   </td>
  </tr>
</table>


<ol>

<li>Viewing & Sharing Educational Content Videos 
<ol>
 
<li><strong>View / Preview Student Content Videos</strong> 
<p>

    As a user (teacher / mentor),  I view a list of student content videos (from various sources like DIKSHA, Khan Academy etc.) which I can filter by grade, subject, topic, chapter, competency, source, time period, difficulty level or language. I can then select a particular video and preview it in a player.
</p>
<p>

    <strong>User Stories</strong>
</p>
<ol>

<li>Some student-centric videos appear as part of the teacher’s lesson plan, with the title, description, source, video length displayed for the video (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/8f87ef40-80bc-43c6-b1cc-24d9ecfd45e3">Link</a>)

<li>The teacher can preview the videos within the application, one at a time
<p>

    <strong>Corner Cases</strong>
</p>
<ol>

<li>If no content videos have been uploaded, the user should see ‘No content videos available’
<p>

    <strong>Admin functionality (configs)</strong>
</p>

<table>
  <tr>
   <td>
</li>
</ol>
</li>
</ol>
</li>
</ol>
</li>
</ol>
   </td>
   <td><strong>Admin Type</strong>
   </td>
   <td><strong>Functionality</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>State Admin
   </td>
   <td>Can configure the content videos visible to the users
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>State Admin
   </td>
   <td>Can configure the filters that will be applicable to the content videos
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>State Admin
   </td>
   <td>Can tag the content videos to all the applicable filters
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>State Admin
   </td>
   <td>Can configure master chapters, and competencies
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>State Admin
   </td>
   <td>Can configure the sources from which these content videos should appear
   </td>
  </tr>
</table>

 
<ol>
 
<li><strong>Share Student Content Videos</strong>
<p>

    As a user (teacher / mentor),  I can share a particular video after a preview or a set of videos (by selecting from the list of videos) through different channels of communication like SMS, WhatsApp, Telegram, Mail etc.
</p>
<p>

    <strong>User Stories</strong>
</p>
<ol>

<li>Post previewing the video, the user can select if he / she wants to share the content video with students (<a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/db4aed1d-fc6b-4ac0-b315-9c0150342e70">Link</a>, <a href="https://xd.adobe.com/view/7a03d507-911d-4acf-5c43-145cb25afbea-0c32/screen/d4b6fc89-6ab7-4b76-ae73-c20fabf8ce8a">Link</a>)

<li>If yes, the user can share either through an SMS to parents using the centralized number or share the link of the video through other channels of communication personally (eg: WhatsApp, Mail, Telegram etc.)

<li>If the user selects centralized SMS, he / she selects the students to whom the message is to be sent. A templatized message with the embedded link of the content video is shared 

<li>If the user selects other personal channels of communication, a template is given with the embedded link which the user can send to different chats on WhatsApp, Mail, Telegram etc.

<li>Similar procedure is followed if the user has selected multiple content videos from the list. The user can share all of them with other people through different channels of communication like SMS, WhatsApp, Telegram, Mail etc in a similar manner

<li>The user also views the message status report in order to see if the messages have been sent to the parents, in case of centralized communication
<p>

    <strong>Corner Cases</strong>
</p>
<ol>

<li>The user should be allowed to select any grade / student in the school to be able to share the content video

<li>In case the state doesn’t have an SMS service, the user sees options for personal communication (like WhatsApp, Mail, Telegram etc.)

<li>User should be able to edit the templatised message when sharing it through personal communication channels
<p>

    <strong>Admin functionalities</strong>
</p>
</li>
</ol>
</li>
</ol>
</li>
</ol>

<table>
  <tr>
   <td>
   </td>
   <td><strong>Admin Type</strong>
   </td>
   <td><strong>Functionality</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>State Admin
   </td>
   <td>Can configure if the users can share the content videos personally
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>State Admin
   </td>
   <td>Can configure the communication service that the users can leverage for centralized communication
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>State Admin
   </td>
   <td>Con configure the templates for the centralized / personal messages
   </td>
  </tr>
</table>

 
<ol>
 
<li><strong>View / Share Recommended Content Videos</strong>
<p>

    As a user (teacher / mentor),  I can view / share recommended videos (based on parameters like average class performance in a particular chapter / competency, upcoming state assessment on a fixed curriculum & FLN-focussed competencies). 
</p>
<p>

    <strong>User Stories</strong>
</p>
<ol>

<li>Some recommended videos which can be viewed by the teacher appear on the landing page of this module based on parameters like  
<ol>
 
<li>Average class performance in a particular chapter / competency 
 
<li>Upcoming state assessment on a fixed curriculum
 
<li>FLN-focussed competencies 
</li> 
</ol>

<li>The user follows the similar process to view / share these videos with the students
<p>

    <strong>Corner Cases</strong>
</p>
<ol>

<li>No recommended videos would appear in case the data required for the set parameters is not available
<p>

    <strong>Admin functionalities</strong>
</p>
</li>
</ol>
</li>
</ol>
</li>
</ol>

<table>
  <tr>
   <td>
   </td>
   <td><strong>Admin Type</strong>
   </td>
   <td><strong>Functionality</strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>State Admin
   </td>
   <td>Can configure the logic-based recommendations and the parameters to be considered for the same
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>State Admin
   </td>
   <td>Can configure if the users can share the content videos personally
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>State Admin
   </td>
   <td>Can configure the communication service that the users can leverage for centralized communication
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>State Admin
   </td>
   <td>Can configure the templates for the centralized / personal messages
   </td>
  </tr>
</table>


<h1><strong>Quantitative Success Metrics (Telemetry)</strong></h1>


<ol>

<li><strong>Lesson Plans for X subject and Y class are being used the most by teachers</strong> 
<ol>
 
<li>Clicks on like button on a lesson plan card
 
<li>Clicks on download button on a lesson plan card
 
<li>Clicks on share button on a lesson plan card
 
<li>Clicks on search button
 
<li>Max chosen filter option on advanced search
 
<li>Max chosen sort option
</li> 
</ol>

<li><strong>X Teachers are exploring lesson plans and looking at a particular lesson plan for an average duration for Y minutes</strong> 
<ol>
 
<li>Clicks on ‘Explore all lesson plans’
 
<li>Duration of looking at a lesson plan (Start time - End time)
 
<li>Clicks on ‘i’ button
</li> 
</ol>

<li><strong>Content Videos for X subject and Y class are being used the most by teachers</strong> 
<ol>
 
<li>Clicks on download button
 
<li>Clicks on share button
 
<li>Clicks on a video thumbnail 
 
<li>Max chosen filter option
 
<li>Max chosen sort option
</li> 
</ol>

<li><strong>X Teachers are sending templatised messages for content videos whereas Y teachers are  sharing the same through other communication channels. X teachers are sharing these with all students at once whereas Y teachers are selecting students to share these with.</strong> 
<ol>
 
<li>Clicks on templatised message 
 
<li>Clicks on via other channels
 
<li>Clicks on all students
 
<li>Clicks on selected students
</li> 
</ol>
</li> 
</ol>
# Templatised Notifications (SMS / WhatsApp)

## A. Spot Assessment

### 1. Unsatisfactory student performance in spot assessment
* **Trigger** - Less than 50% marks in spot assessment
* **Content** - 
   - Dear < Name of the Parent >, your ward < Name of the student > has scored < x% > marks in a class assessment. Kindly focus on your ward’s studies. - < Name of the teacher > < Name of the school >
   - नमस्कार, प्रिय < अभिभावक का नाम >, आपके वार्ड < छात्र का नाम > ने कक्षा मूल्यांकन में < x% > अंक प्राप्त किए हैं। कृपया अपने बच्चे की पढ़ाई पर ध्यान दें। - < शिक्षक का नाम > < स्कूल का नाम >

### 2. Satisfactory student performance in spot assessment
* **Trigger** - More than 85% marks in spot assessment
* **Content** - 
   - Dear < Name of the Parent >, your ward < Name of the student > has scored < x% > marks in a class assessment. Congratulations and keep focussing on your ward’s studies to maintain this performance. - < Name of the teacher > < Name of the school >
   - नमस्कार, प्रिय < अभिभावक का नाम >, आपके वार्ड < छात्र का नाम > ने कक्षा मूल्यांकन में < x% > अंक प्राप्त किए हैं। बधाई और इस प्रदर्शन को बनाए रखने के लिए अपने बच्चे की पढ़ाई पर ध्यान केंद्रित करते रहें। - < शिक्षक का नाम > < स्कूल का नाम >

### 3. Absenteeism of a student in spot assessment
* **Trigger** - Students who did not take spot assessment
* **Content** - 
   - Dear < Name of the Parent >, your ward < Name of the student > was absent in the school today < today's date > and did not take the class assessment. This will affect his / her marks. Kindly send your ward to school regularly. - <Name of the teacher> <Name of the school>
   - नमस्कार, प्रिय < अभिभावक का नाम >, आपका वार्ड < छात्र का नाम > आज < आज की तारीख > को स्कूल में अनुपस्थित था / थी और इस वजह से कक्षा का मूल्यांकन नहीं किया। इससे उसके अंक प्रभावित होंगे। कृपया अपने बच्चे को नियमित रूप से स्कूल भेजें। - <शिक्षक का नाम> <स्कूल का नाम>

## B. State Assessment

### 1. Unsatisfactory student performance in state assessment
* **Trigger** - Less than 50% marks in state assessment
* **Content** - 
   - Dear < Name of the Parent >, your ward < Name of the student > has scored < x% > marks in a state assessment. Kindly focus on your ward’s studies. - < Name of the teacher > < Name of the school >
   - नमस्कार, प्रिय < अभिभावक का नाम >, आपके वार्ड < छात्र का नाम > ने स्टेट मूल्यांकन में < x% > अंक प्राप्त किए हैं। कृपया अपने बच्चे की पढ़ाई पर ध्यान दें। - < शिक्षक का नाम > < स्कूल का नाम >

### 2. Satisfactory student performance in state assessment
* **Trigger** - More than 85% marks in state assessment
* **Content** - 
   - Dear < Name of the Parent >, your ward < Name of the student > has scored < x% > marks in a state assessment. Congratulations and keep focussing on your ward’s studies to maintain this performance. - < Name of the teacher > < Name of the school >
   - नमस्कार, प्रिय < अभिभावक का नाम >, आपके वार्ड < छात्र का नाम > ने स्टेट मूल्यांकन में < x% > अंक प्राप्त किए हैं। बधाई और इस प्रदर्शन को बनाए रखने के लिए अपने बच्चे की पढ़ाई पर ध्यान केंद्रित करते रहें। - < शिक्षक का नाम > < स्कूल का नाम >

### 3. Absenteeism of a student in state assessment
* **Trigger** - Students who did not take state assessment
* **Content** - 
   - Dear < Name of the Parent >, your ward < Name of the student > was absent in the school on < assessment date > and did not take the state assessment. This will affect his / her marks. Kindly send your ward to school regularly. - < Name of the teacher > < Name of the school >
   - नमस्कार, प्रिय < अभिभावक का नाम >, आपका वार्ड < छात्र का नाम > < मूल्यांकन की तारीख > को स्कूल में अनुपस्थित था / थी और इस वजह से स्टेट मूल्यांकन नहीं किया। इससे उसके अंक प्रभावित होंगे। कृपया अपने बच्चे को नियमित रूप से स्कूल भेजें। - < शिक्षक का नाम > < स्कूल का नाम >

***

# In-App Notifications

## A. Spot Assessment

### 1. Notification to view full report for spot assessments for the class
* **Trigger** - Generation of full report for spot assessments for the class
* **Content** - 
   - Thanks for taking the spot assessment for < Class XYZ >. Click here to view the detailed spot assessment report.
   - < कक्षा XYZ > का स्पॉट असेसमेंट लेने के लिए धन्यवाद। विस्तृत स्पॉट असेसमेंट रिपोर्ट देखने के लिए यहां क्लिक करें।
* **Action** - Full spot assessment report for <Class XYZ>

## B. State Assessment

### 1. Notification for a new state assessment to submit scores
* **Trigger** - New state assessment uploaded
* **Content** - 
   - New < State Assessment X > added! Submit scores for < class A > & < subject B > by < submission date >.
   - नया <स्टेट असेसमेंट X> अपडेट! <30 जून> तक <कक्षा ए> और <विषय बी> के लिए स्कोर जमा करें।
* **Action** - Student list for the new state assessment X for < class A > & < subject B >

### 2. Reminder to submit state assessments scores 2 days before submission date (if not done till then)
* **Trigger** - 2 days before submission date of a state assessment
* **Content** - 
   - Reminder: < 2 days > left to submit the scores of < X assessment > for < Class A > and Subject < B >. Submit it by the < submission date >!
   - ध्यान दें: < कक्षा ए > और < विषय बी > के लिए < X असेसमेंट > के स्कोर जमा करने के लिए < 2 दिन > शेष हैं। इसे < सबमिशन तिथि > तक जमा करें!
* **Action** - Student list for the state assessment X for < Class A > and < Subject B > 

### 3. Notification to view full report post state assessment submission for the class
* **Trigger** - Generation of full report for state assessments for the class
* **Content** - 
   - Reminder: Thanks for submitting the scores for < X assessment > for < Class A > and < Subject B >. Click here to view the detailed state assessment report.
   - ध्यान दें: < कक्षा ए > और < विषय बी > के लिए < X असेसमेंट > के लिए स्कोर सबमिट करने के लिए धन्यवाद। विस्तृत राज्य मूल्यांकन रिपोर्ट देखने के लिए यहां क्लिक करें।
* **Action** - Full state assessment report for the state assessment X for < Class A > and < Subject B >


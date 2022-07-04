**Q1: What are the different use cases that will be enabled offline for the user?**

All the use cases are mentioned here. Although there are multiple use cases that have been thought through, the design will not turn into offline-first and will just be resilient to the network connections in remote areas.

***

**Q2: How will these use cases be enabled for the user?**

The data required for the use cases (eg: student attendance marked offline) will be stored locally on the user’s device (either on the browser or by using Index DB or both through fallback).

***

**Q3: How will the data be stored locally?**

In addition to all the data points captured while using the application, the data stored will have an action time and a sync time associated with it. The action time would refer to the time when the action was taken in the application (eg: student attendance was marked). The sync time would refer to the time when the data captured will be synced, in presence of internet connection.

***

**Q4: What happens if a teacher tries to mark attendance post the submission time set by the admin?**

The UI will get locked post the submission time set by the admin i.e. nobody will be able to mark attendance post the set submission time.

***

**Q5: What happens if a teacher marks attendance (offline) before submission time, but syncs post the same?**

Sync can happen anytime, given the action time was before the submission time set by the admin. Hence, the data will be recorded and the report will get updated accordingly. The report will also show an ‘updated at’ variable for the user.

***

**Q6: What happens if multiple teachers have marked attendance for the same class, with and without internet connections?**

The data will keep on getting updated with the one having the latest timestamp in the action time captured i.e. the last one would win, irrespective of offline or online connections. The report will also be updated as and when there is an update in the data captured.

***

**Q7: Will an API be available to make any changes in attendance at the backend?**

Yes, an API will be available in order to make any corrections / changes to the student or teacher / mentor / monitor attendance at the backend.

In Logic app, you would often come across a scenario to differentiate between the original run and if the run is resubmitted via the Logic app portal(or Rest API)

the Resubmitted Runs reuse Client Tracking ID of the Original Run, so they can be correlated. So

IF RUNID= ClientTrackingID THEN Original RUN

IF RUNID ≠ ClientTrackingID THEN Resubmitted RUN.

To differentiate in Portal

ORIGINAL RUN

![ORIGINAL RUN portal](https://github.com/Logic-App-Support-Team/Blogs/blob/master/Original-Run-portal.png)


RESUBMITTED RUN

![Resubmitted_Portal](https://github.com/Logic-App-Support-Team/Blogs/blob/master/Resubmitted-Run-portal.png)


2. To Differenciate at Runtime

You can get the ClientTrackingID using “@trigger().clientTrackingId” function and RunId using “@workflow().run.name” function 

“RUNID”           : {“inputs”: “@workflow().run.name”
“ClientTrackingID”: {“inputs”: “@trigger().clientTrackingId”,


 ORIGINAL RUN

 ![ResubmittedRuntime](https://github.com/Logic-App-Support-Team/Blogs/blob/master/Original-Run-Runtime.png)
                   
 RESUBMITTED RUN

![resubmittedRuntime](https://github.com/Logic-App-Support-Team/Blogs/blob/master/Resubmitted-Run-Runtime.png)

 
Written by 
Shashidharan Krishnan                   
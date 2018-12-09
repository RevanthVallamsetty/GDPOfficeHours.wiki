## **System requirements:**
| FR S.No | Description | Use case | Priority Rank|
|------|---------------------|-----|-|
||**# User Functional Requirements:**||
|1<a id="FR1"></a>| The system MUST display their availability status indicator all the time|[4](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-4),[7](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-7)|2|  
|2<a id="FR2"></a>| The system MUST display professors schedule up to date.|[7](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-7)|1|
|3<a id="FR3"></a>| The system MUST provide an option to book an appointment at a particular time and date|[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-8)|3|
|4<a id="FR4"></a>| The system MUST take a picture of the student while booking to avoid masquerading as another student|[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-8)|10|
|5<a id="FR5"></a>| The system MAY provide countdown before taking a picture.|[10](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-10)|11|
|6<a id="FR6"></a>| The system MUST validate the entered SId|[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-8)|4|
|7<a id="FR7"></a>| The system MUST NOT book 2 appointments at the same time.|[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-8)|5|
|8<a id="FR8"></a>| The system MUST show the slot as unavailable once an appointment is made at that time|[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-8)|6|
|9<a id="FR9"></a>| The system MUST provide an option to leave a message|[9](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-9)|9|
|10<a id="FR10"></a>|The system MAY have an option for a video call with professor|[9](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-9)|13|
|11<a id="FR11"></a>|The system MAY have an option for a voice call with professor|[9](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-9)|12|
|12<a id="FR12"></a>|The system MUST save a photo including the timestamp that students take it with their paper while submissions|[10](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-10)|7|
|13<a id="FR13"></a>|The system SHOULD allow the student to retake a picture if it isn't clear |[10](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-10)|8|
||||
|| **# Admin Functional Requirements:**||
|14<a id="FR14"></a>| The system MUST display user, the welcome page or splash screen once a user visits the application.|[1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-1)|18|
|15<a id="FR15"></a>|The system MUST allow the user to sign up|[1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-1)|9|
|16<a id="FR16"></a>|The system MUST require users SId, username, password while sign up.|[1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-1)|10|
|17<a id="FR17"></a>|The system MUST provide security by password protection ie. ( by using his username and password )|[1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-1)|11|
|18<a id="FR18"></a>|The system MUST allow existing users to log in with username and password.|[2](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-2),[13](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-13)|12|
|19<a id="FR19"></a>|The system MUST display the home page to the admin, once logged in.|[2](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-2)|13|
|20<a id="FR20"></a>|The system MUST allow the admin to logout from the application.|[13](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-13)|14|
|21<a id="FR21"></a>|The system MUST prompt the user about the unfinished task before logging out.|[13](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-13)|15|
|22<a id="FR22"></a>| The system MUST display a message when logout is done successfully.|[13](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-13)|16|
|23<a id="FR23"></a>|The system MUST display the login page when the logout is done successfully.|[13](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-13)|17|
|24<a id="FR24"></a>|The system MUST allow admin to create the schedule|[3](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-3)|1|
|25<a id="FR25"></a>|The system MUST allow admin to make changes in already existing schedule|[4](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-4)|2|
|26<a id="FR26"></a>|The system MAY allow trusted other people update their schedule via giving authorization|[4](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-4)|24|
|27<a id="FR27"></a>|The system MUST save the weeks schedule of professor with time and day.|[3](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-3)|3| 
|28<a id="FR28"></a>|The system MUST notify admin after an appointment is made.|[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-8),[9](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-9),[10](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-10),[11](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-11)|4|
|29<a id="FR29"></a>|The system SHOULD provide with the number of appointments made that day or week|[11](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-11)|19|
|30<a id="FR30"></a>| The system MUST sync the appointments and class timings to user regular calendar|[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-8),[11](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-11)|5|
|31<a id="FR31"></a>|The system MUST notify when a new message is left.|[5](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-5),[12](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-12)|7|
|32<a id="FR32"></a>|The system MUST show admin messages.|[5](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-5)|6|
|33<a id="FR33"></a>|The system MAY provide a clear difference between read and unread messages.|[5](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-5)|20|
|34<a id="FR34"></a>|The system MUST provide all the pictures taken for submissions in order of time.|[10](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-10)|8|
|35<a id="FR35"></a>|The system SHOULD provide a basic or previous template for messages|[4](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-4)|21| 
|36<a id="FR38"></a>|The system SHOULD provide a basic or previous template for notes.|[4](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-4)|22|
|37<a id="FR37"></a>|The system MAY provide suggestions while typing SID.|[9](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-9)|23|
|38<a id="FR38"></a>| The system SHOULD let admin add students into the database.|[3](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-3),[4](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-4),[6](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Use-Cases#use-case-scenario-6enhancement)|19|
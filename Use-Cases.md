# **Use Case Diagram:**
Use case diagram is behavior diagrams which describe a set of actions (use cases) that system or application should or can perform in association with users of the system known as actors. Each use case describes the possible actions of the user and valuable result to the users.

## Actors:
* Students
* Faculty (Admin)

## Use Cases:
### Faculty:
* Faculty registration 
* Login 
* Schedule office hours 
* Updating office hours 
* View messages 
* Adding students
* scheduled appointments 
* Alert messages
* Logout


### Student:
* View office hours and alerts 
* Schedule appointment 
* Leave a message to faculty 
* Capturing pictures 

# Use Case Scenarios: #  


## Use case scenario 1:
**Use case name:**    Faculty Registration  
**Story:**            Faculty should create an account to access the system.   
**Primary Actor:**    Faculty  
**Level:**            User goal  
**Scope:**            System level  
**Normal sequences:** 
1. Once the faculty visit the website, he/she can able to see the welcome home page with faculty registration ([FR 14](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR14)) 
2. The faculty was able to create a new account. ([FR 15](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR15))
3. The application opens registration form that includes Username, email address, password. ([FR 16](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR16))  
4. The faculty is authenticated based on username and a new account is created for if authentication is a success. ([FR 17](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR17)) 
                 
## Use case scenario 2: 
**Use case name:** Login  
**Story:**	Faculty provides username and password to login. The application authorizes and navigates to the faculty dashboard on success.  
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1. Faculty should enter his/her unique user id. ([FR 18](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR18)) 
2. Faculty should enter his/her password.  ([FR 18](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR18)) 
3. On submit, the application should navigate to dashboard if login is a success. ([FR 18](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR18)) 
4. The system will display the home page once logged in. ([FR 19](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR19)) 

## Use case scenario 3: 
**Use case name:** Schedule Office hours  
**Story:**	Faculty should be able to schedule his office hours into the system.<br>
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty selects schedule office hours that redirects to the schedule page. ([FR 24](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR24))
2.  In the schedule, page faculty enters his/her office hours and submits. ([FR 24](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR24), [27](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR24))
3.  submitted schedule should be saved to the database and reflected for the student. ([FR 38](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR38))


## Use case scenario 4:  
**Use case name:** Updating Office hours  
**Story:**	Faculty should be able to update office hours if there is already an entry.<br>
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty should be able to see scheduled office hours if he/she already created a schedule. ([FR 24](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR24))
2.  Editing of the existing schedule should be enabled for the faculty by providing some templates. ([FR 25](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR25), [26](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR36), [36](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR36), [35](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR35))
3.  Faculty saves the updated changes and these should be persisted in the database. ([FR 38](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR38))
4.  The updated schedule should be reflected for the student. ([FR 1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR1))

## Use case scenario 5:  
**Use case name:** View messages  
**Story:**	faculty should be able to view messages left by his/her students.<br>
**Primary Actor:**	Faculty <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty should be able to click on view messages. ([FR 31](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR31), [32](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR32))
2.  The faculty is navigated to view messages page. ([FR 32](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR32))
3.  List of messages should be displayed to faculty and unread messages should have a different color. ([FR 33](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR33))
4.  Messages read by faculty should be archived. ([FR 33](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR33))

## Use case scenario 6:(enhancement)  
**Use case name:** Adding students  
**Story:**	Faculty should be able to add the respective students of the sections he/she teaches
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  After login faculty should be able to add students. ([FR 38](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR38))
2.  Faculty should be able to pull the students based on the sections or add SID of students either using CSV or excel. ([FR 38](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR38))

## Use case scenario 7: 
**Use case name:** View office hours and alerts <br>
**Story:**	Student should be able to view office hours and any alerts.<br>
**Primary Actor:**	Student <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  A student should be able to see office hours of the faculty. ([FR 1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR1), [2](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR2))
2.  Students should also be able to see the alert messages posted by faculty. ([F 1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR1),[2](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR2) )
3.  A student should be able to do this without login. ([FR 1](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR1),[2](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR2))

## Use case scenario 8:
**Use case name:**  synchronization of schedule appointment to google calendar  <br>
**Story:**	Student should be able to schedule an appointment and synchronized to the Google calendar of the advisor. <br>
**Primary Actor:**	Student <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  A student should be able to schedule an appointment by providing his/her sID.([FR 3](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR3),[6](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR6))
2.  The system should check for conflicts and notify the student if any. ([FR 4](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR4),[7](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR7),[8](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR8))
3.  A mail should be sent to the instructor. ([FR 28](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR28))
4.  A student should schedule their appointment by providing their name, email ID and SID. After scheduling, the appointment details of the student is synchronized to the Google calendar. ([FR 30](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR30))

## Use case scenario 9: 
**Use case name:** Leave a message to faculty <br>
**Story:**	Student should be able to leave a message to the instructor in the form of text or video messages<br>
**Primary Actor:**	Student <br>
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.  The student should be able to leave a message to the instructor by providing his/her sid. ([FR 9](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR9), [37](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR37))<br>
2. Instead of sending the textual message students should able to send video messages to the instructor with his/her 919# number. ([FR 10](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR10),[11](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR11))<br>
3.  The message should display on faculty dashboard in messages section. ([FR 28](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR28))

## Use case scenario 10:<br>
**Use case name:** Capturing pictures of the important papers <br>
**Story:** Student should be able to send the pictures of their important papers to the instructor <br>
**Primary Actor:** Student<br>
**Level:** User goal<br>
**Scope:** System<br>
**Normal sequence:**<br>
1. A traditional method like collecting the papers from the students and maintaining the records makes the instructor work even more difficult instead of maintaining the records manually the student should able to capture a photo of the paper and send it to the instructor by providing his/ her SID. ([FR 12](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR12), [13](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR13), [5](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR5))<br>
2. The system provides the countdown before taking the picture. ([FR 5](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR5)) 
3. The system provides all the pictures taken for submission in the order of the time. ([FR 34](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR34))
4. This message should be displayed on a faulty dashboard in the message section. ([RF 28](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR28))

## Use case scenario 11:<br>
**Use case name:** Faculty views scheduled appointments<br>
**Story:** All the scheduled appointments by the students should be displayed on the  calendar of the instructor with time.<br>
**Primary Actor:** Instructor<br>
**Level:** User goal<br>
**Scope:** System<br>
**Normal sequence :**<br>
1. Whenever student books for an appointment and if it confirmed it should reflect on the instructor calendar with the time. ([FR 28](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR28), [30](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR30))
2. The faculty should able to see the number of appointments scheduled in a day or week. ([FR 29](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR29))  


## Use case scenario 12:<br>
**Use case name:** Alert Messages <br>
**Story:** faculty should able to notify the students with messages<br>
**Primary Actor:** Faculty <br>
**Level:** User goal <br>
**Scope:** System <br>
**Normal sequence:**<br>
If the faculty has important message , out of station or sick etc. , he/she should able to notify the student immediately on the notification board. ([FR 31](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR31))

## Use case scenario 13:  
**Use case name:** Logout <br>
**Story:**	Faculty clicks on Logout and his/her session is terminated.  
**Primary Actor:**	Faculty  
**Level:**	User goal  
**Scope:**	System  
**Normal sequence:**  	
1.	When Faculty login the user session starts. ([FR 18](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR18))
2.	When faculty clicks on logout the user session terminates and navigates back to login. ([FR 20](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR20), [21](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR21), [22](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR22)) 
3.	On logout click if there are any unsaved changes user should be prompted before ending the session. ([FR 22](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR22), [23](https://github.com/RevanthVallamsetty/GDPOfficeHours/wiki/Functional-Requirements#FR23))


# **Diagram:**
![](https://github.com/RevanthVallamsetty/GDPOfficeHours/blob/master/Office%20Hours.png)
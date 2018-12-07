**Data that needs to be stored:**
* Appointments(Date & time,student info) made by the students.
* The photos of the papers that the students turned in.
* The office hours of the faculty.
* Notes/messages by the faculty.
* Notes/messages by the student.

**Database:**
* Data is stored in a Non-relational database - MongoDB.
* Parse on Back4App which provides Backend As A Service for data storage and operations.
* Backend of the parse is MongoDB.

**Security**
* Protecting master key
* Use https to make connections
* Validate data sent by users
* Don’t let users have access to sensitive data from others
* Require authentication

**Performance**
* Use efficient queries
* Write restrictive queries
* Avoid count operations
* Use client-side caching

**Access Limitations**
* The professor is limited to access account until he/she provides username and password 
* The professor is restricted to login until he/she resister with their username, password, email ID and phone number.
* The students are restricted to add, update, modify the office hours of the faculty.
* There is a limited access to the students while scheduling their appointments.
* The students are not allowed to view the messages 
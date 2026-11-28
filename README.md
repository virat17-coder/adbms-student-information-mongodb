# adbms-student-information-mongodb
ADBMS capstone project: student information database using MongoDB, with commands, screenshots, and project report.
Student Information Database (ADBMS Capstone)
A simple student information database built with MongoDB. It demonstrates inserting student documents, searching/filtering records, and updating a student's marks.
Student
- Name: VIRAT KASHYAP
- Roll No.: 2601560011
- Subject: Advanced Database Management Systems (ADBMS)
Technology
- MongoDB Community Server
- MongoDB Compass / mongosh
Database design
- Database: studentdb
- Collection: students
- Fields: rollNo, name, course, semester, marks
MongoDB automatically adds a unique _id field to each document.
Run the project
1. Install and start MongoDB Community Server.
2. Open MongoDB Compass and connect to mongodb://localhost:27017, or open mongosh.
3. Run the commands in student_project.mongodb.js. The script creates the sample records, runs search queries, and updates roll number 101 to 88 marks.
4. In Compass, open studentdb > students to view the documents.
Commands demonstrated
- insertOne() adds a student record.
- find() reads records and applies filters.
- updateOne() updates a matching record using $set.
- $gte filters marks that are greater than or equal to a threshold.
Evidence and report
- ADBMS_Capstone_Report.pdf contains the 5-page project report, command explanations, and screenshots.
- The screenshots/ folder contains the Compass execution screenshots.
Sample results
The collection contains Aman Sharma (roll no. 101, BCA, semester 4, 88 marks) and Muskan Verma (roll no. 102, BCA, semester 4, 90 marks). The query { marks: { $gte: 85 } } returns both records.
Scope
This is a small academic demonstration. It does not include a web application, login system, attendance module, or delete operation evidence.

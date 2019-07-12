Name : Rohini Lokare

Assignment (1): Create Schema for NoSQL database containing Online course taking module. 

1  . Database --------- onlinecoursedb 
	use onlinecoursedb 
*****************************************
2. Collections / Table
- User
- course
- user_courses
- Questions
- Answer
- Assignment
-UserAssignmentDetails



Collections :

**User Collection** 

db.createCollection("User")
-----------------------------
db.User.insert([{
... user_id : 1,
... user_name : "rohini",
... user_contact : 8308811170
... },
{ user_id : 2, user_name : "Rani", user_contact : 9823568691 }, 
{ user_id : 3, user_name : "rohit", user_contact : 9956823147 }, 
{ user_id : 4, user_name : "vaibhav", user_contact : 7458623153 },
{ user_id : 05, user_name : "Rahul", user_contact : 9825668691 }, 
{ user_id : 06, user_name : "rakul", user_contact : 956565557 }])

-----------------------------------

db.User.find()

** Course Collection** 

db.createCollection("course")

db.course.insert([{
... course_id : 1,
... course_name : "Java"
... },
... {
... course_id : 2,
... course_name : "Ruby"
... },
{ course_id : 3, course_name : "Machine Learning" },
{ course_id : 4, course_name : "Java Script" }, 
{ course_id : 5, course_name : "Python" },
{ course_id : 6, course_name : "Angular JS" }, 
{ course_id : 7, course_name : "ReactJS" }
])


db.course.find()


*********************** User Courses Collection****************
 db.createCollection(“user_courses”)

-------------------------- 
 db.user_courses.insert([{
... user_id : 1,
... course_id : 2
... },
... {
... user_id : 1,
... course_id : 5
... },
... {
... user_id : 2,
... course_id : 3
... },
... {user_id : 3,
... course_id : 3
... },
{ user_id : 4, course_id : 5 }, 
{ user_id : 5, course_id : 7 }, 
{ user_id : 6, course_id : 5 }, 
{user_id : 2, course_id : 3 }
])


--------------------------- 
db.user_courses.find()


***************************   Question Collection *******************
 db.createCollection("Questions") 
----------------------------------------------------- 

for(var i = 1; i < 200 ; i++){
... db.Questions.insert([{Que_id : i  , Question : “ what is your name ?”},
{Que_id : i+1  , Question : “ what is your surname?”}
{Que_id : i+2  , Question : “ what is your school name ?”}
{Que_id : i+3  , Question : “ whose your best friend ? ”}
{Que_id : i+4  , Question : “ what are the types of data? ”}
{Que_id : i+5  , Question : “ what is machine learning ”}
)
... }

------------------------ 
db.Questions.find() 

***************************** Answer Collection *************************** 
db.createCollection("Answer")
------------------------------------------------
 db.Answer.insert([
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d41"), "ans_id" : 1, "correct_answer" : "A", "Que_id" : 1, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d42"), "ans_id" : 2, "correct_answer" : "B", "Que_id" : 2, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d43"), "ans_id" : 3, "correct_answer" : "C", "Que_id" : 3, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d44"), "ans_id" : 4, "correct_answer" : "D", "Que_id" : 4, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d45"), "ans_id" : 5, "correct_answer" : "A", "Que_id" : 5, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d46"), "ans_id" : 6, "correct_answer" : "B", "Que_id" : 6, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d47"), "ans_id" : 7, "correct_answer" : "C", "Que_id" : 7, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d48"), "ans_id" : 8, "correct_answer" : "D", "Que_id" : 8, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d49"), "ans_id" : 9, "correct_answer" : "A", "Que_id" : 9, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d4a"), "ans_id" : 10, "correct_answer" : "B", "Que_id" : 10, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d4b"), "ans_id" : 11, "correct_answer" : "C", "Que_id" : 11, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d4c"), "ans_id" : 12, "correct_answer" : "D", "Que_id" : 12, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d4d"), "ans_id" : 13, "correct_answer" : "A", "Que_id" : 13, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d4e"), "ans_id" : 14, "correct_answer" : "B", "Que_id" : 14, "options" : "A,B,C,D" },
{ "_id" : ObjectId("5d271eccd1fd6d8d60ec2d4f"), "ans_id" : 15, "correct_answer" : "C", "Que_id" : 15, "options" : "A,B,C,D" }
])


********************* Course Question ******************************* 
 db.createCollection(“CourseQuestion”)

----------------------------------------------- 

for(var i=0 ; i<4 ; i++){
... db.CourseQuestion.insert({course_id : 1 , Que_id : i})
... }

for(var i=4 ; i<10 ; i++){
... db.CourseQuestion.insert({course_id : 2 , Que_id : i})
... }

for(var i=10 ; i<15 ; i++){
... db.CourseQuestion.insert({course_id : 3 , Que_id : i})
... }

for(var i=15 ; i<20 ; i++){
... db.CourseQuestion.insert({course_id : 4, Que_id : i})
... }

for(var i=20 ; i<25; i++){
... db.CourseQuestion.insert({course_id : 5, Que_id : i})
... }

for(var i=25 ; i<30; i++){
... db.CourseQuestion.insert({course_id : 6, Que_id : i})
... }

*********************** User Assignment Details Collection ************** 
db.createCollection(“UserAssignmentDetails”)
------------------------------------------------------------
db.UserAssignmentDetails.insert([
	{
	"user_id" : 1,
	"Course_id" : 1,
	"Ass_id" : 1,
	"Que_id" : 2,
	"Ans_id" : 2,
	"Answer" : "B"
	},
		{
	"user_id" : 2,
	"Course_id" : 2,
	"Ass_id" : 2,
	"Que_id" : 10,
	"Ans_id" : 10,
	"Answer" : "B"
	},
	{
	"user_id" : 3,
	"Course_id" : 3,
	"Ass_id" : 3,
	"Que_id" : 17,
	"Ans_id" : 17,
	"Answer" : "C"
	},
	{
	"user_id" : 3,
	"Course_id" : 3,
	"Ass_id" : 3,
	"Que_id" : 18,
	"Ans_id" : 18,
	"Answer" : "C"
	},
	{
	"user_id" : 1,
	"Course_id" : 1,
	"Ass_id" : 5,
	"Que_id" : 25,
	"Ans_id" : 25,
	"Answer" : "B"
	}])

******************************************************************************
*****************************     Query      **************************************
******************************************************************************
1. Find out Courses Belongs to user
Query :
--------------------------------- display all user courses----------------
db.user_courses.aggregate({
$lookup:
    {
        from: "course",
        localField: "course_id",
        foreignField : "course_id",
        as: "course_name"
    }
}).toArray();



-------------------------------- For particular user ID ,Course Names------------
db.user_courses.aggregate([{
$lookup:
    {
        from: "course",
        localField: "course_id",
        foreignField : "course_id",
        as: "Course_Details"
    }
},
{
	$match :{
	"user_id" : 1
	}
},
{
	"$project": {
		"Course_Details": {"course_name": 1}
	}
}
]).toArray();

  
2. How many questions assignment of course user answered

db.UserAssignmentDetails.find(
   {
      $and: [
         {"user_id": 1}, {"Course_id": 1}
      ]
   }
).count()                                                                                                                                                          

3. Number of user who has completed course. Course will be considered complete if all the
question under all the assignment are answered





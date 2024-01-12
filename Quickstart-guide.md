This QuickStart guide is here to explain the main features of the SYREM new software for exam creation and management. 

# 1. Set up data 
First, you are going to need to set up your data through this two functions : 

`node cli.js displayFileNames`

`node cli.js loadQB <file_name>`

In the parser directory, there are stored all the files from the Sryem national question bank in the SujetB_data directory. Usually, there is no need of using all of them. That's why, the teacher will specify at the beginning the files he wants to use for creating, modifying and comparing tests.


# 2. Exam creation 
If you want to create a test, you can use the following function that will also create a vCard for the teacher : 

`node cli.js createTest`

If you want to create or edit a vcard without makeing a test:

`node cli.js makeVcard`


To add questions to the creation list (question are added from the question bank originally set up through step 1) : 

`node cli.js addQuestion`


To remove questions from it : 

`node cli.js rmQuestion`


When test is finished (between 15 and 20 question without doubles), you can create the test : 
`node cli.js finish`

For each feature, the software will ask the teacher's name and then show the list of available in creation tests that you will be able to choose from.

# 3. Exam simulation 
If you want to simulate an exam from a student point of view and get a report of the results : 
`node cli.js takeTest`


# 4. Exam management 
You can through this software analyze an exam type of question profile creating a histogram to visualize so : 

`node cli.js visualizeProfile <file1> <file2> ... <fileN>`

You can also compare tests with other question banks : 

`node cli.js compare <file1> <fil2> ... <fileN>`

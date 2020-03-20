## 1. Introduction
### 1.1. Version Control

![version](https://user-images.githubusercontent.com/48491124/77170492-2a134500-6acc-11ea-942d-8aca88234caf.PNG)

### 1.2. Overview

The interaction of the platform with the user will be tested. We will test how fast, good, and prompt results are in the requirements. We will test how quickly and well we meet the requirements.

### 1.3. Scope

This document provides a brief explanation about what will be our test cases, when we are testing and how we are going to test our system.

### 1.4. Terminology

![terminology](https://user-images.githubusercontent.com/48491124/77171957-44e6b900-6ace-11ea-849d-1cd40ba5bec5.PNG)

## 2. Features To Be Tested 

* Login and register functions.
* The accuracy of the data flow that occurs in the database in operations such as creating users and creating courses.
* Filtering the courses according to their criteria such as category, course level, region which the course is given, subcategories etc.   
* It will be tested whether a schedule has been created in accordance with the requests of teachers and students.

### 2.1. Accuracy of The Data Flow

We will test users' profiling and authentication processes.

### 2.2. Filtering

It will be examined whether the search results that meet the search criteria entered by the users are available.

### 2.3. Schedule

The testers will choose courses on the schedule, and it will be tested to see if they can create schedules as they wish.
The testers will choose courses and it will be tested to see if they can create schedules as they want.

### 2.4. Graphical User Interface (GUI)

In project, graphical user interface components are used. GUI section consists of login page, register page, student page, teacher page, event page, course page and communication pages. The GUI section also consists of other small parts. In the GUI section, the panel includes testing the functions of the GUI components used, such as buttons.

## 3. Item Pass/Fail Criteria 

### 3.1. Exit Criteria

* 100% of the test cases are executed.
* 95% of the test cases passed.
* All High and Medium Priority test cases passed.

## 4. Test Design Specifications 

### 4.1. Graphical User Interface (GUI)

#### 4.1.1. Subfeatures To Be Tested 

##### 4.1.1.1. Login Button (GUI.LOGIN.BTN)

The data entered by the user to login to the site must be verified and must connect the user to the system.

##### 4.1.1.2. Register Button (GUI.REGISTER.BTN)

The data entered by the user to register on the site should be added to the database.

##### 4.1.1.3. Search Lesson Link (GUI.SEARCH_LESSON.LNK)

The user enters the course criteria and the system shows the search results that meet the criteria to the user.

##### 4.1.1.4. View Schedule Link (GUI.VIEW_SCHEDULE.LNK)

It shows the lessons the user takes in the system on the curriculum.

##### 4.1.1.5. Edit Schedule Link (GUI.EDIT_SCHEDULE.LNK)

The user clicks the selected course on the curriculum; can postpone, cancel, add notes to that course.

##### 4.1.1.6. Create Course Link (GUI.CREATE_COURSE.LNK)

Teachers registered in the system can create a new courese by determining the information of the course and the time interval on the curriculum.

##### 4.1.1.7. Course Details Link (GUI.COURSE_DETAILS.LNK)

The user sees the details of the course that he chose from the results from the course search.

##### 4.1.1.8. Event Details Link (GUI.EVENT_DETAILS.LNK)

All details of the event selected by the user are displayed (date, location, etc.).

##### 4.1.1.9. Contact Link (GUI.CONTACT.LNK)

The user writes his message in the textbox and s/he transmits it to the system.

##### 4.1.1.10. Nodification Link (GUI.NOTICE.LNK)

The user's notifications are listed and the user can select one and review the details.

##### 4.1.1.11. Teacher Profile Link (GUI.TEACHER_PROFILE.LNK)

When the user select the teacher he/she click the teachers profile then the page shows the detailed information about the teacher.

#### 4.1.2. Test Cases

Here list all the related test cases for this feature. 

![testcases](https://user-images.githubusercontent.com/48491124/77181418-559e2b80-6adc-11ea-9f77-1a0d28a56216.png)

## 5. Detailed Test Cases 


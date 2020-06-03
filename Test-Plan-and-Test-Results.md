## Table of Contents

#### [1. Introduction](#intro)  

* [1.1. Version Control](#version)
* [1.2. Overview](#overview)
* [1.3. Scope](#scope)
* [1.4. Terminology](#terminology)

#### [2. Features To Be Tested](#feat)
 
* [2.1. Accuracy of The Data Flow](#acc)
* [2.2. Filtering](#filt)
* [2.3. Schedule](#sce)
* [2.4. Graphical User Interface (GUI)](#gui)

#### [3. Item Pass/Fail Criteria](#passfail) 

* [3.1. Exit Criteria](#exit)

#### [4. Test Design Specifications](#tds)
 
* [4.1. Graphical User Interface (GUI)](#guii)
* * [4.1.1. Subfeatures To Be Tested](#sub)
* * * [4.1.1.1. Login Button (GUI.LOGIN.BTN)](#f1)
* * * [4.1.1.2. Register Button (GUI.REGISTER.BTN)](#f2)
* * * [4.1.1.3. Search Lesson Link (GUI.SEARCH_LESSON.LNK)](#f3)
* * * [4.1.1.4. View Schedule Link (GUI.VIEW_SCHEDULE.LNK)](#f4)
* * * [4.1.1.5. Edit Schedule Link (GUI.EDIT_SCHEDULE.LNK)](#f5)
* * * [4.1.1.6. Create Course Link (GUI.CREATE_COURSE.LNK)](#f6)
* * * [4.1.1.7. Course Details Link (GUI.COURSE_DETAILS.LNK)](#f7)
* * * [4.1.1.8. Event Details Link (GUI.EVENT_DETAILS.LNK)](#f8)
* * * [4.1.1.9. Contact Link (GUI.CONTACT.LNK)](#f9)
* * * [4.1.1.10. Nodification Link (GUI.NOTICE.LNK)](#f10)
* * * [4.1.1.11. Teacher Profile Link (GUI.TEACHER_PROFILE.LNK)](#f11)
* [4.1.2. Test Cases](#tc)

#### [5. Detailed Test Cases](#dtc)

* [5.1. GUI.LOGIN.BTN](#g1)
* [5.2. GUI.REGISTER.BTN](#g2)
* [5.3. GUI.SEARCH_LESSON.LNK](#g3)
* [5.4. GUI.VIEW_SCHEDULE.LNK](#g4)
* [5.5. GUI.EDIT_SCHEDULE.LNK](#g5)
* [5.6. GUI.CREATE_COURSE.LNK](#g6)
* [5.7. GUI.COURSE_DETAILS.LNK](#g7)
* [5.8. GUI.EVENT_DETAILS.LNK](#g8)
* [5.9. GUI.CONTACT.LNK](#g9)
* [5.10. GUI.NOTICE.LNK](#g10)
* [5.11. GUI.TEACHER_PROFILE.LNK](#g11)

#### [6. Test Results](#test)

* [6.1 Individual Test Results](#itest)
* [6.2 Summary of Test Results](#stest)
* [6.3 Exit Criteria](#ecriter)
* [6.4 Known Problems](#knowprob)
* [6.5 Conclusion](#conc)

#### [7. References](#reference)


<a name="intro"/>

## 1. Introduction

<a name="version"/>

### 1.1. Version Control

![version](https://user-images.githubusercontent.com/48491124/77170492-2a134500-6acc-11ea-942d-8aca88234caf.PNG)

<a name="overview"/>

### 1.2. Overview

The interaction of the platform with the user will be tested. We will test how fast, good, and prompt results are in the requirements. We will test how quickly and well we meet the requirements.

<a name="scope"/>

### 1.3. Scope

This document provides a brief explanation about what will be our test cases, when we are testing and how we are going to test our system.

<a name="terminology"/>

### 1.4. Terminology

![terminology](https://user-images.githubusercontent.com/48491124/77171957-44e6b900-6ace-11ea-849d-1cd40ba5bec5.PNG)

<a name="feat"/>

## 2. Features To Be Tested 

* Login and register functions.
* The accuracy of the data flow that occurs in the database in operations such as creating users and creating courses.
* Filtering the courses according to their criteria such as category, course level, region which the course is given, subcategories etc.   
* It will be tested whether a schedule has been created in accordance with the requests of teachers and students.

<a name="acc"/>

### 2.1. Accuracy of The Data Flow

We will test users' profiling and authentication processes.

<a name="filt"/>

### 2.2. Filtering

It will be examined whether the search results that meet the search criteria entered by the users are available.

<a name="sce"/>

### 2.3. Schedule

The testers will choose courses on the schedule, and it will be tested to see if they can create schedules as they wish.
The testers will choose courses and it will be tested to see if they can create schedules as they want.

<a name="gui"/>

### 2.4. Graphical User Interface (GUI)

In project, graphical user interface components are used. GUI section consists of login page, register page, student page, teacher page, event page, course page and communication pages. The GUI section also consists of other small parts. In the GUI section, the panel includes testing the functions of the GUI components used, such as buttons.

<a name="passfail"/>

## 3. Item Pass/Fail Criteria 

<a name="exit"/>

### 3.1. Exit Criteria

* 100% of the test cases are executed.
* 95% of the test cases passed.
* All High and Medium Priority test cases passed.

<a name="tds"/>

## 4. Test Design Specifications 

<a name="guii"/>

### 4.1. Graphical User Interface (GUI)

<a name="sub"/>

#### 4.1.1. Subfeatures To Be Tested 

<a name="f1"/>

##### 4.1.1.1. Login Button (GUI.LOGIN.BTN)

The data entered by the user to login to the site must be verified and must connect the user to the system.

<a name="f2"/>

##### 4.1.1.2. Register Button (GUI.REGISTER.BTN)

The data entered by the user to register on the site should be added to the database.

<a name="f3"/>

##### 4.1.1.3. Search Lesson Link (GUI.SEARCH_LESSON.LNK)

The user enters the course criteria and the system shows the search results that meet the criteria to the user.

<a name="f4"/>

##### 4.1.1.4. View Schedule Link (GUI.VIEW_SCHEDULE.LNK)

It shows the lessons the user takes in the system on the curriculum.

<a name="f5"/>

##### 4.1.1.5. Edit Schedule Link (GUI.EDIT_SCHEDULE.LNK)

The user clicks the selected course on the curriculum; can postpone, cancel, add notes to that course.

<a name="f6"/>

##### 4.1.1.6. Create Course Link (GUI.CREATE_COURSE.LNK)

Teachers registered in the system can create a new course by determining the information of the course and the time interval on the curriculum.

<a name="f7"/>

##### 4.1.1.7. Course Details Link (GUI.COURSE_DETAILS.LNK)

The user sees the details of the course that he chose from the results from the course search.

<a name="f8"/>

##### 4.1.1.8. Event Details Link (GUI.EVENT_DETAILS.LNK)

All details of the event selected by the user are displayed (date, location, etc.).

<a name="f9"/>

##### 4.1.1.9. Contact Link (GUI.CONTACT.LNK)

The user writes his message in the textbox and s/he transmits it to the system.

<a name="f10"/>

##### 4.1.1.10. Nodification Link (GUI.NOTICE.LNK)

The user's notifications are listed and the user can select one and review the details.

<a name="f11"/>

##### 4.1.1.11. Teacher Profile Link (GUI.TEACHER_PROFILE.LNK)

When the user select the teacher he/she click the teachers profile then the page shows the detailed information about the teacher.

<a name="tc"/>

#### 4.1.2. Test Cases

Here list all the related test cases for this feature. 

![testcases](https://user-images.githubusercontent.com/48491124/77184683-2fc75580-6ae1-11ea-85c6-e05218d16127.png)

<a name="dtc"/>

## 5. Detailed Test Cases 

<a name="g1"/>

### 5.1. GUI.LOGIN.BTN

![4](https://user-images.githubusercontent.com/48491124/77187911-3efcd200-6ae6-11ea-8e35-1bd2af4998c1.PNG)

<a name="g2"/>

### 5.2. GUI.REGISTER.BTN

![5](https://user-images.githubusercontent.com/48491124/77187972-59cf4680-6ae6-11ea-93ea-cdeddbd45753.PNG)

<a name="g3"/>

### 5.3. GUI.SEARCH_LESSON.LNK

![6](https://user-images.githubusercontent.com/48491124/77187982-5c31a080-6ae6-11ea-9617-3ba6a9d7a16c.PNG)

<a name="g4"/>

### 5.4. GUI.VIEW_SCHEDULE.LNK

![7](https://user-images.githubusercontent.com/48491124/77187987-5e93fa80-6ae6-11ea-8ea6-bd4e15b147a2.PNG)

<a name="g5"/>

### 5.5. GUI.EDIT_SCHEDULE.LNK

![8](https://user-images.githubusercontent.com/48491124/77187992-60f65480-6ae6-11ea-8cb8-df9cd9cd142d.PNG)

<a name="g6"/>

### 5.6. GUI.CREATE_COURSE.LNK

![9](https://user-images.githubusercontent.com/48491124/77189664-fabf0100-6ae8-11ea-933c-d4ff0707cb42.PNG)

<a name="g7"/>

### 5.7. GUI.COURSE_DETAILS.LNK

![10](https://user-images.githubusercontent.com/48491124/77188031-6b185300-6ae6-11ea-8ff1-2ecd7377a544.PNG)

<a name="g8"/>

### 5.8. GUI.EVENT_DETAILS.LNK

![11](https://user-images.githubusercontent.com/48491124/77188039-6eabda00-6ae6-11ea-826c-ba6860f0ca34.PNG)

<a name="g9"/>

### 5.9. GUI.CONTACT.LNK

![12](https://user-images.githubusercontent.com/48491124/77188050-710e3400-6ae6-11ea-84d8-475dcff58730.PNG)

<a name="g10"/>

### 5.10. GUI.NOTICE.LNK

![13](https://user-images.githubusercontent.com/48491124/77188059-74092480-6ae6-11ea-884a-e6b17eb343e5.PNG)

<a name="g11"/>

### 5.11. GUI.TEACHER_PROFILE.LNK

![14](https://user-images.githubusercontent.com/48491124/77188069-79ff0580-6ae6-11ea-8069-b65101521ebb.PNG)

<a name="test"/>

## 6. Test Results

<a name="itest"/>

### 6.1 Individual Test Results

![t1](https://user-images.githubusercontent.com/48491124/83665602-4d7e6400-a5d4-11ea-81c1-344ba70325be.PNG)

<a name="stest"/>

### 6.2 Summary of Test Results

![t2](https://user-images.githubusercontent.com/48491124/83666153-2a07e900-a5d5-11ea-9ed5-0932f82b1bd5.PNG)

We have executed 11 test cases and 10 test cases are passed. Also, all the high and 2 of the
medium priority test cases are passed. Exit criteria is met.

<a name="ecriter"/>

### 6.3 Exit Criteria

We have executed all test cases and 96% of test cases are passed. Also, 95% of high and
medium priority test cases are passed. Software development activities are completed within
the anticipated timeline. Exit criteria is met.

![t3](https://user-images.githubusercontent.com/48491124/83667412-0180ee80-a5d7-11ea-9fb5-54355aa3531e.PNG)

<a name="knowprob"/>

### 6.4 Known Problems

All the events are not prepared in time. Due to this fact, test case is failed. The problem will
be solved when event database and page are added.

<a name="conc"/>

### 6.5 Conclusion

This section includes the test results of the “Private Tutoring Application” project. The test
cases are implemented and 96% of the test cases are completed successfully. Software
development activities are completed within the anticipated time. Current stage of the project
is available to use. Failed test cases will be solved in time in order to increase the quality.

<a name="reference"/>

## 7. References

[1] "Software Requirements Specification," [Online], Avaible: https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Private-Tutoring-Application/wiki/Software-Requirements-Specification-(SRS)

[2]"Software Design Document," [Online], Avaible: https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Private-Tutoring-Application/wiki/Software-Design-Document-(SDD)
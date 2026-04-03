# Coursera Web Application

Coursera is a commercial online learning platform (education technology “software as a service”) that delivers courses, certificates, and degrees from universities and companies worldwide.

## Key Functionalities
1. Browse Courses
2. Enroll in Courses
3. Video Lectures
4. Assignments & Quizzes
5. Certificates
6. Progress Tracking


## Navigation Flow
1. Search Courses
    --> Top search bar
2. Browse Categories
    --> Top menu → Explore
3. Course Page
    --> Click any course
4. Enroll
    --> Course page 
        --> “Enroll” button
5. Learning Dashboard
    --> Top-right 
        -->My Learning
6. Progress
    --> Inside course 
        --> modules/sections


## Coursera 3 functionalities, with 2 scenarios and their corresponding steps.

### Functionality 1: Enroll in Course

#### Scenario 1: Successful enrollment

Feature: Course Enrollment

Scenario: User enrolls in a course
  Given: the user is logged in
  When: the user selects a course
  And: clicks enroll
  Then: the user should be enrolled in the course


#### Scenarion 2: Not logged in

Feature: Course Enrollment

Scenario: Enrollment without login
  Given: the user is not logged in
  When: the user tries to enroll
  Then: the user should be prompted to log in


### Functionality 2: Watch Video Lectures

#### Scenario 1: Play Video

Feature: Watch Lecture

Scenario: User plays a lecture video
  Given: the user is enrolled in a course
  When: the user clicks play
  Then: the video should start playing

#### Scenario 2: Poor Internet

Feature: Watch Lecture

Scenario: Video buffering
  Given: the user has slow internet
  When: the user plays a video
  Then: the video should buffer


### Functionality 3: Complete Quiz

#### Scenario 1: Pass Quiz

Feature: Course Quiz

Scenario: User passes a quiz
  Given: the user is taking a quiz
  When: the user submits correct answers
  Then: the user should pass the quiz

#### Scenario 2: Fail Quiz

Scenario: User fails a quiz
  Given: the user is taking a quiz
  When: the user submits incorrect answers
  Then: the user should fail the quiz






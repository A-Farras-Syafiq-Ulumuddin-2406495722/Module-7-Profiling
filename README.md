# Performance Results

## .✦ ݁˖ Before Optimizing .✦ ݁˖

### Endpoint `/AllStudent`
__JMeter__
![all_student.PNG](src/main/resources/assets/all_student.PNG)
__IntelliJ Profiling__
![all_student_ms.PNG](src/main/resources/assets/all_student_ms.PNG)
__Non-GUI__
![all_student_nongui.PNG](src/main/resources/assets/all_student_nongui.PNG)

### Endpoint `/HighestGPA`
__JMeter__
![highest_gpa.PNG](src/main/resources/assets/highest_gpa.PNG)
__IntelliJ Profiling__
![highest_gpa_ms.PNG](src/main/resources/assets/highest_gpa_ms.PNG)
__Non-GUI__
![highest_gpa_nongui.PNG](src/main/resources/assets/highest_gpa_nongui.PNG)

### Endpoint `/AllStudentNames`
__JMeter__
![all_student_name.PNG](src/main/resources/assets/all_student_name.PNG)
__IntelliJ Profiling__
![all_student_name_ms.PNG](src/main/resources/assets/all_student_name_ms.PNG)
__Non-GUI__
![all_student_name_nongui.PNG](src/main/resources/assets/all_student_name_nongui.PNG)

## .✦ ݁˖ After Optimizing .✦ ݁˖

### JMeter
`AllStudent`![all_student_after.PNG](src/main/resources/assets/all_student_after.PNG)
`HighestGPA`![highest_gpa_after.PNG](src/main/resources/assets/highest_gpa_after.PNG)
`AllStudentNames`![all_student_name_after.PNG](src/main/resources/assets/all_student_name_after.PNG)

### IntelliJ Profiling
![all_method_after_optimize_ms.PNG](src/main/resources/assets/all_method_after_optimize_ms.PNG)

## Summary
After refactoring the method listed on the list by optimizing to gain best performance, 
the result gave performance has run into 89% increase which the method related `AllStudent`
has the best record.


# Reflection

### 1. What is the difference between the approach of performance testing with JMeter and profiling with IntelliJ Profiler in the context of optimizing application performance?
JMeter got the information from
simulating a group of users sending requests to a target server while
Profiling got the information by identifying how system resources
use CPU and such. We can conclude that JMeter testing is based from outside
while profiling testing is based from inside.

To be precisely, JMeter are more general perspective while Profiling
are more specific, code-level details.

### 2. How does the profiling process help you in identifying and understanding the weak points in your application?
When I tried profiling on method related to `AllStudents` I can see how much
CPU Time it used to just run the method and it is big. So whenever I saw
a method (other than the starting method) that use a lot CPU Time, I can assume
it is the 'weak points' of my application.

### 3. Do you think IntelliJ Profiler is effective in assisting you to analyze and identify bottlenecks in your application code?
It is and it is efficient too. I use IntelliJ IDE for developing this
tutorial and to start using the profiler it just need a click right away.
Also IntelliJ Profiler has some features like Flame Graph, which it really has
that visual functional works.

### 4. What are the main challenges you face when conducting performance testing and profiling, and how do you overcome these challenges?
I am not sure. But I think it has something to do with the data.

### 5. What are the main benefits you gain from using IntelliJ Profiler for profiling your application code?
Obviously, it is efficient and easy to identify the weak points of the application.
It also comes with different tools other than Flame Graph like Timeline where
it tells you which second that the method is running.

### 6. How do you handle situations where the results from profiling with IntelliJ Profiler are not entirely consistent with findings from performance testing using JMeter?
We can use Logging, I think.

### 7. What strategies do you implement in optimizing application code after analyzing results from performance testing and profiling? How do you ensure the changes you make do not affect the application's functionality?
I do by refactoring the code and finding the best solution for performance.
We can also do some testing like unit testing or regression testing so we can
know that the refactoring does not affect the app's functionality.
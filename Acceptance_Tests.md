**Feature: Adding a Task**    
Scenario: User wants to add a new task to a list  
Given: Richard Little is logged in  
And: The user has a Project 1 list  
And: Project one three uncompleted tasks.  
When: The user presses add new task while in Project 1  
Then: The System requests a Title and description and possible labels  
And: The System sets the Priority of task to low and sets due date to Today when creating the task.   


Scenario: User wants to add a new task to a sublist.  
Given: Betty Cole is logged in  
And: The user has a Project 1 list and Project 2 list  
And: Project 2 has a sublist Part 1 with three tasks.   
When: The user press add new task while in the Part 1 sublist  
Then: The System requests a Title and description and possible labels  
And: The System sets the Priority of task to low and sets due date to Today when creating the task.   


Scenario: User wants to add a new task to the Upcoming list.  
Given: Jermaine Mckinley is logged in  
When: The User presses add new task while in the Upcoming list  
Then: The System requests a Title and description and possible labels  
And: The System sets the Priority of task to low and sets due date to Today when creating the task.  


**Feature: Adding a Label**  
Scenario: User would like to add a label to a task  
Given: John Cole is logged in  
And: The user selects a list from project 1   
When: User selects add label to task in list  
Then: User labels the selected task  

Scenario: User wants to add a label to a created sub task  
Given: John Cole is logged in  
And: The user selects a task from list  
When: User selects add label to sub task in task  
Then: User labels the selected task  

**Feature: Remove Label**  
Scenario: User wants to remove a label from a Task.  
Given: John Verst is logged in  
And: The user has a  Project 1 list  
And: Project 1 contains Task 1.0 that is labeled “Optional”  
When: The user navigates to Task 1.0 and clicks Remove Label “Optional”  
Then: The System removes the label from Task 1.0  


Scenario: User wants to remove a label from a Sub-Task.  
Given: Ashley Juarez is logged in  
And: The user has a Project 1 list with a Part 1 sublist  
And: Part 1 contains Task 1.0 that is labeled “Important” and “Urgent”  
When: The user navigates to Task 1.0 and clicks Remove Label and then “Urgent”  
Then: The System removes the label “Urgent” from Task 1.0  


Scenario: The User attempts to remove a label that doesn’t exist  
Given: Brenda Hoskins is logged in  
And: The user has a Project 1 list and Project 2 list  
And: Project 1 list contains sublist Part 1, Task 1.0, and Task 2.0  
And: Task 1.0 has no labels.  
When: The user navigates to Task 1.0 and clicks Remove Label  
Then: The System displays a message to the user that Task 1.0 doesn’t have any labels to remove.  


**Feature: Reschedule an overdue task**  
Scenario: The User wants to reschedule an Overdue Task  
Given: Isaac Loomis is logged in  
And: The user has a Project 1 and Project 2 list  
And: Project 1 contains three tasks and a sublist Part 1.  
And: Task 3.0 was originally in Project 1 but is now in the Overdue list.  
When: The user navigates to the Overdue list and selects Task 3.0 to reschedule for tomorrow.  
Then: The System changes Task 3.0 back to Project 1 list and changes it’s due date to the following day.  

**Feature: Moving Tasks**   
Scenario: User needs to move tasks between lists  
Given: John Cole is logged in  
And: The user has project 1 list and project 2 with list of completed tasks  
When: User selects move task from 1 to 2   
Then: Task moves from project 1 list to project 2 completed list  

Scenario: User wants to move sub tasks from completed from one list to another   
Given: John Cole is logged in  
And: The user has project 1 list and project 2 with list of completed tasks   
When: User selects move sub task from 1 to 2   
Then: Sub task moves from project 1 task to project 2 completed task   

**Feature: Duplicate a Task**   
Scenario: User needs to duplicate a task  
Given: John Cole is logged in  
And: User has project 1 list  
When: User selects duplicate task in project 1  
Then: Task is duplicated in list  

Scenario: User needs to duplicate old task  
Given: John Cole is logged in  
And: User has tasks in project 1 list  
When: User selects duplicate old task in project 1  
Then: Old task is duplicated in list  

Scenario: User needs to duplicate sub task  
Given: John Cole is logged in  
And: User has tasks in project 1 list  
When: User selects duplicate sub task in project 1  
Then: Sub task is duplicated in task  

Scenario: User needs to duplicate completed sub task  
Given: John Cole is logged in  
And: User has tasks in project 1 list  
When: User selects duplicate completed sub task in project 1  
Then: Completed sub task is duplicated in task  

**Feature: Mark a Task Complete**  
Scenario: User needs to mark task as complete  
Given: John Cole is logged in  
And: Project 1 has list of tasks and project 2 has list of completed tasks  
When: User selects an item and marks as complete  
Then: Item is marked as completed and move to project 2  

Scenario: User need to mark a sub task as complete  
Given: John Cole is logged in  
And: Project 1 has list of tasks and project 2 has list of completed tasks  
And: Tasks in list contains sub tasks that are completed  
When: User selects a sub task and marks as complete  
Then: Sub task is marked as completed   

Scenario: User wants to mark uncompleted task as complete  
Given: John Cole is logged in  
And: Project 1 contains list of task  
When: User selects mark task as complete  
Then: System prompts user that task isn't complete  
And: System ask user if they would like to mark task as complete anyways  

**Feature: Show Completed Tasks**   
Scenario: User needs the completed tasks to be displayed  
Given: John Cole is logged in  
And: Project 1 has two items, and 2 completed tasks  
When: User selects project 1  
Then: The completed tasks for that list are displayed  

Scenario: User wants to show completed tasks that has been deleted  
Given: John Cole is logged in  
And: Project 1 has two items, and 2 completed tasks, Task 1 and 2  
And: Task 1 has been deleted  
When: User selects project 1, Task 1  
Then: User gets an error message stating that Task 1 doesn't exit  

**Feature: Move Completed Tasks back to Original List**   
Scenario: User have to move a task from the completed lists back to the original list  
Given: John Cole is logged in  
And: The user has project 1 list and project 2 with list of completed tasks  
When: User unmarks a task as complete  
Then: Task moves back to project 1  

**Feature: Setting Priority of Tasks**   
Scenario: User wants to change the priority of a Task in a list  
Given: Jack Keating is logged in  
And: The user has a Project 1 list  
And: Project 1 contains three tasks  
And: Task 1.0 has a priority of Low  
When: The user navigates to Task 1.0 and clicks change Priority to High  
Then: The System changes the priority of Task 1.0 to High  

Scenario: User wants to change the priority of a Task in a sublist  
Given: Owen Ruggeri is logged in  
And: The user has a Project 1 and Project 2 list  
And: Project 1 contains three tasks and a sublist Part 1.  
And: Part 1 contains Task 3.3 which has a priority of Medium  
When: the user navigates to Task 3.3 and clicks change Priority to Highest  
Then: The System changes the priority of Task 3.3 to Highest.  

**Feature: Making a Subtask**  
Scenario: User is creating a sub task from a task  
Given: John Cole is logged in  
And: Project 1 contain list of all tasks  
When: User selects a task and create a task within  
Then: System categorize as a sub task  

**Feature: Show Completed Tasks**
Scenario: User needs the completed tasks to be displayed  
Given: John Cole is logged in   
And: Project 1 has two items, and 2 completed tasks  
When: User selects project 1  
Then: The completed tasks for that list are displayed    

Scenario: User wants to show completed tasks that has been deleted  
Given: John Cole is logged in  
And: Project 1 has two items, and 2 completed tasks, Task 1 and 2  
And: Task 1 has been deleted   
When: User selects project 1, Task 1  
Then: User gets an error message stating that Task 1 doesn't exit  

**Feature: Move Completed Subtask**  
Scenario: User wants to move completed sub task  
Given: John Cole is logged in  
And: Project 1 has two tasks, Task 1 and 2  
And: Task 1 sub tasks and Task 2 contain completed sub task  
When: User selects completed sub task in task 1 and move to task 2
Then: Sub task is moved to Task 2 containing completed sub tasks  

**Feature: Duplicate a Subtask**   
Scenario: User needs to duplicate completed sub task  
Given: John Cole is logged in  
And: User has tasks in project 1 list  
When: User selects duplicate completed sub task in project 1  
Then: Completed sub task is duplicated in task  


**Feature: Complete a Subtask**  
Scenario: User wants to complete a sub task  
Given: John Cole is logged in  
And: List A contains a series of sub tasks in a task  
And: Sub tasks contains several to do lists     
When: User selects a sub task  
Then: To do list in sub task is displayed  
Then: User completes to do list in sub task  
And: User selects complete after going through to do list  
Then: System recognizes sub task as complete  

**Feature: Adding a List**   
Scenario: The User wants to create a new list  
Given: Jenna Nurge is logged in  
And: The user has a Project 1 and Project 2 list  
And: Project 1 has three task and Project 2 has two sublists  
When: User select create new list  
Then: The System asks for a title and then creates the list  

Scenario: The User attempts to create a new list called “Today”   
Given: Dustin Peak is logged in  
And: The user has a Project 1 list  
And: The user has selected to create a new list.  
When: The user inputs the list title as “Today”  
Then: The System displays Invalid Title and asks for a different title.   


**Feature: Removing a List**   
Scenario: User wants to remove a List  
Given: Fred Vanfleet is logged in  
And: The user has a Project 1 list and a Project 2 list  
And: Project 2 contains a sublist Part 1 and three tasks  
When: The user navigates to Project 2 and clicks Remove List  
Then: The System deletes Project 2 and its contents.   

Scenario: User attempts to remove the Upcoming List  
Given: Pascal Siakam is logged in  
And: the user has a Project 1 list containing three tasks  
When: The user navigates to the Upcoming List and clicks Remove List  
Then: The System tells the user that it cannot remove this list.  

**Feature: Select a List for Display**  
Scenario: User is selecting a specific list to display  
Given: John Cole is logged in  
And: The user has a Project 1 list and Project 2 list  
When: User selects Project 1  
Then: Display Project 1 list  

**Feature: Creating a Sublist**  
Scenario: User wants to create a Sublist  
Given: Lebron James is logged in  
And: The user has a Project 1 and Project 2 list.  
And: Project 2 contains three tasks and two Sublists called Part 1 and Part 2.  
When: The user navigates to Project 2 and selects Create Sublist  
Then: The System requests a Title and then creates the sublist.  


**Feature: Moving a Sublist**   
Scenario: User wants to move a sublist from one list to another.  
Given: Nikola Jokic is logged in  
And: The User has a Project 1 and Project 2 list  
And: Project 1 contains sublists Part 1 and Part 2  
And: Part 1 contains five tasks.   
When: The User navigates to Part 1 sublist and selects Move Sublist to Today list  
Then: The system moves the Part 1 sublist to the Today list.  

**Feature: Make a Sublist into a List**  
Scenario: User wants to change a sublist into a List  
Given: Joel Embiid is logged in  
And: The user has a Project 1 list  
And: Project 1 contains a Part 1 and Part 2 sublist.  
When: The user navigates to Part 2 and clicks Change Sublist to List.  
Then: The System changes Part 2 to a list and sets the priority and date to default.  

**Feature: Remove a Sublist**  
Scenario: User wants to remove a Sublist  
Given: Kevin Durant is logged in  
And: The user has a Project 1 and Project 2 list  
And: Project 1 contains 4 Sublist including Part 1, 2, 3, and 4  
And: Part 3 contains three tasks.   
When: The user navigates to the Part 3 Sublist and clicks remove Sublist  
Then: The System removes the Part 3 Sublist and its contents.  

**Feature: Admin Password Reset**  
Scenario: User needs to reset password.  
Given: Admin is logged in  
When: Admin navigates to correct user and selects reset password  
Then: The System Prompts new password to user and verifies that the user entered it correctly twice.  
And: The system sets the new password.  

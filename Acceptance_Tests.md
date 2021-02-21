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

**Feature: Duplicate a Task**  

**Feature: Mark a Task Complete**  

**Feature: Show Completed Tasks**  

**Feature: Move Completed Tasks back to Original List**  

**Feature: Setting Priority of Tasks**  

**Feature: Making a Subtask**  

**Feature: Move Completed Subtask**  

**Feature: Duplicate a Subtask**  

**Feature: Complete a Subtask**  

**Feature: Adding a List**  

**Feature: Removing a List**  

**Feature: Select a List for Display**  

**Feature: Creating a Sublist**  

**Feature: Moving a Sublist**  

**Feature: Make a Sublist into a List**  

**Feature: Remove a Sublist**  

**Feature: Admin Password Reset**  
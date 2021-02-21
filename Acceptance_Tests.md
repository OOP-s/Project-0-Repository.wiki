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

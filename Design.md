**Implementation Class Diagram:**
![Alternate Image Text](images/ImplementationClassDiagram.png "Implementation Class Diagram")  

**Design Patterns:**
We consider how we can create four permanent instances of a Project namely the Today, Upcoming, Overdue, and Completed Projects. How can we add this to our program design. Since Tasks would always be represented on one of these four lists as well as the user created lists. We would also need to delete tasks from these lists when the parent list of the a given task is removed by the user. It also seems like searching and filtering our current design is going to problematic to come up with the methods necessary.

**Sequence Diagrams:**  

**Adding a Task**  
![](images/AddTaskSequenceDiagram.png "Add Task")  
**Add/Remove a Label**  
![](images/SequenceDiagramAddRemoveLabel.png "Add and Remove Label")  
**Reschedule an Overdue Task**  
![](images/SequenceDiagramRescheduleOverdueTasks.png "Reschedule Tasks")  
**Moving Tasks**  
![](images/SequenceDiagramMoveTasks.png "Move Task")  
**Duplicate a Task**
![](images/SequenceDiagramDuplicatingTask.png "Duplicate a Task")    
**Mark a Task/Subtask Complete**  
![Alternate Image Text](images/MarkTaskComplete.png "Mark a Task/Subtask Complete")
**Show Completed Tasks**  
![Alternate Image Text](images/ShowCompletedTasks.png "ShowCompletedTasks")
**Move Completed Tasks back to Original List**  
![](images/SequenceDiagramMoveTaskToOriginal.jpg "Moving a task")
**Setting Priority of Tasks**  
![](images/SequenceDiagramSettingPriority.png "SettingPriority" )  
**Making a Subtask**  
![Alternate Image Text](images/CreateSubTask.png "Creates a Subtask")
**Move Completed Subtask**  
![Alternate Image Text](images/SubtaskCompleteToOriginal.png "SubtaskCompleteToOginal")
**Duplicate a Subtask**   
![Alternate Image Text](images/SubtaskDuplicate.png "SubtaskDuplicate")
**Adding a List**  
![](images/SequenceDiagramAddingList.jpg "Adding a List")
**Removing a List**
![](images/SequenceDiagramRemovingList.jpg "Removing a List")  
**Select List for Display**  
![Alternate Image Text](images/DisplayList.png "Select a list for display")  
**Creating a Sublist**  
![Alternate Image Text](images/CreateSubList.png "Creates a Sublist")  
**Moving a Sublist**  
![](images/SequenceDiagramMoveSublists.png "Moves Sublist")   
**Make a Sublist into a List**  
![Alternate Image Text](images/SublistConvert.png "SublistConvert")  
<<<<<<< HEAD
**Remove a Sublist** 
![](images/DeleteSubList.png "Remove a Sublist")  
**Admin Password Reset** 
![](images/AdminChangePassword.png "Change Password")    
=======
**Remove a Sublist**   

**Admin Password Reset**   
>>>>>>> 247bed22e1339a950265888f35fc1d04c33468e4

**UI Design**  
![Alternate Image Text](images/AdminPage.png "Admin Page")

![Alternate Image Text](images/AdminPopup.png "Admin Popup")

![Alternate Image Text](images/ErrorPopup.png "Error Popup")

![Alternate Image Text](images/LoginScreen.png "Login Screen")

![Alternate Image Text](images/ProjectPopup.png "Project Popup")

![Alternate Image Text](images/Right-ClickMenus.png "Right-Click Menus")

![Alternate Image Text](images/SplashScreen.png "Splash Screen")

![Alternate Image Text](images/SubprojectPopup.png "Subproject Popup")

![Alternate Image Text](images/SubtaskPopup.png "Subtask Popup")

![Alternate Image Text](images/TaskPopup.png "Task Popup")

![Alternate Image Text](images/UserTaskManager.png "User Task Manager")

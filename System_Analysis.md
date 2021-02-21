![Alternate Image Text](/home/garrett/git/Group_Project/Project-0-Repository/Project-0-Repository.wiki/images/UseCaseDiagram.png "Use Case Diagram")

Tasks

| Adding a Task |    | Actions Preformed by Actor:      |    | Responses from the System:                                                                      |
|---------------|----|----------------------------------|----|-------------------------------------------------------------------------------------------------|
|               | 1  | Press Log in                     |    |                                                                                                 |
|               |    |                                  | 2  | Asks for Login Info                                                                             |
|               | 3  | Enters Login Info                |    |                                                                                                 |
|               |    |                                  | 4  | Verifies Login Info, if invalid displays error and goes back to step 2, otherwise display lists |
|               | 5  | Selects List to create a task in |    |                                                                                                 |
|               |    |                                  | 6  | Changes to chosen list                                                                          |
|               | 7  | Press Add New Task               |    |                                                                                                 |
|               |    |                                  | 8  | Asks for Title                                                                                  |
|               | 9  | Enters Title                     |    |                                                                                                 |
|               |    |                                  | 10 | Asks for Description                                                                            |
|               | 11 | Enters Description               |    |                                                                                                 |
|               |    |                                  | 12 | Asks for labels                                                                                 |
|               | 13 | Enters Labels                    |    |                                                                                                 |
|               |    |                                  | 14 | Sets Priority of task to Low                                                                    |
|               |    |                                  | 15 | Sets due date to Today                                                                          |
|               |    |                                  | 16 | Creates and displays Task                                                                       |
|               | 17 | Logs out                         |    |                                                                                                 |
|               |    |                                  | 18 | Returns to Login Screen                                                                         |

| Adding a label |    | Actions by Actor:       |    | Responses:                                    |
|----------------|----|------------------------ |----|-----------------------------------------------|
|                | 1  | Initiate Program        |    |                                               |
|                |    |                         | 2  | Display login screen                          |
|                | 3  | Enter login information |    |                                               |
|                |    |                         | 4  | Verify login information and display use list |
|                | 5  | Selects List            |    |                                               |
|                |    |                         | 6  | Display list                                  |
|                | 7  | Select task             |    |                                               |
|                |    |                         | 8  | Display task options                          |
|                | 9  | Select add label        |    |                                               |
|                |    |                         | 10 | Add label                                     |
|                | 11 | Select save             |    |                                               |
|                |    |                         | 12 | Save changes                                  |
|                | 13 | Select shut down system |    |                                               |
|                |    |                         | 14 | Log user out and shut down                    |

| Remove Label |    | Actions Performed by Actor |    | System                                  |
|----------    |--- |--------------------------  |--- |--------------------------------------   |
|              |  1 | Initiate program           |    |                                         |
|              |    |                            |  2 | Display splash screen/prompt login      |
|              |  3 | Enter Login info           |    |                                         |
|              |    |                            |  4 | Verify Login info, display user's lists |
|              |  5 | Select list                |    |                                         |
|              |    |                            |  6 | Display list                            |
|              |  7 | Select task                |    |                                         |
|              |    |                            |  8 | Display task                            |
|              |  9 | Select label               |    |                                         |
|              |    |                            | 10 | Show label options                      |
|              | 11 | Select remove label        |    |                                         |
|              |    |                            | 12 | remove label                            |
|              | 13 | Click shutdown             |    |                                         |
|              |    |                            | 14 | Save info, logout user, shutdown        |

| Reschedule an overdue task |    | Actions Performed by Actor |    | System                    |
|--------------------------  |--- |------------------------    |--- |-------------------------- |
|                            |  1 | Initiate program           |    |                                            |
|                            |  2 |                            |  2 | Display splash screen/prompt login         |
|                            |  3 | Enter Login info           |    |                                            |
|                            |  4 |                            |  4 | Verify Login info, display user's lists    |
|                            |  5 | Select overdue list        |    |                                            |
|                            |  6 |                            |  6 | Display overdue list                       |
|                            |  7 | Select task                |    |                                            |
|                            |  8 |                            |  8 | Display task                               |
|                            |  9 | Select reschdule           |    |                                            |
|                            | 10 |                            | 10 | Display options for reschedule             |
|                            | 11 | Select date to reschedule  |    |                                            |
|                            | 12 |                            | 12 | Remove from overdue list, set new due date |
|                            | 13 | Click shutdown             |    |                                            |
|                            | 14 |                            | 14 | Save info, logout user, shutdown           |

| Moving Tasks |    | Actions Performed By Actor |    | Responses From the System                                                |
|--------------|----|----------------------------|----|--------------------------------------------------------------------------|
|              |  1 | Presses log in             |    |                                                                          |
|              |    |                            |  2 | Asks for login info                                                      |
|              |  3 | Enters login info          |    |                                                                          |
|              |    |                            |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|              |  5 | Picks a list               |    |                                                                          |
|              |    |                            |  6 | Changes to the chosen list                                               |
|              |  7 | Chooses a task in the list |    |                                                                          |
|              |    |                            |  8 | Provides options to perform on the task                                  |
|              |  9 | Chooses to move the task   |    |                                                                          |
|              |    |                            | 10 | Ask what list to move to                                                 |
|              | 11 | Enter the chosen list      |    |                                                                          |
|              |    |                            | 12 | Moves the task to the chosen list                                        |
|              | 13 | Logs out                   |    |                                                                          |
|              |    |                            | 14 | Returns to login screen                                                  |

| Duplicating a task |    | Actions Performed By Actor    |    | Responses From the System                                                |
|--------------------|----|-------------------------------|----|--------------------------------------------------------------------------|
|                    |  1 | Presses log in                |    |                                                                          |
|                    |    |                               |  2 | Asks for login info                                                      |
|                    |  3 | Enters login info             |    |                                                                          |
|                    |    |                               |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                    |  5 | Picks a list                  |    |                                                                          |
|                    |    |                               |  6 | Changes to the chosen list                                               |
|                    |  7 | Chooses a task in the list    |    |                                                                          |
|                    |    |                               |  8 | Provides options to perform on the task                                  |
|                    |  9 | Chooses to duplicate the task |    |                                                                          |
|                    |    |                               | 10 | Creates a copy of the task in the same list                              |
|                    | 11 | Logs out                      |    |                                                                          |
|                    |    |                               | 12 | Returns to log in screen                                                 |

| Mark a Task as Complete |    | Actions by Actor:      |    | Responses:                                                  |
|-------------------------|----|------------------------|----|-------------------------------------------------------------|
|                         | 1  | Initiate Program       |    |                                                             |
|                         |    |                        | 2  | Display login screen                                        |
|                         | 3  | Enter login information|    |                                                             |
|                         |    |                        | 4  | Verify login information and display use list               |
|                         | 5  | Select List            |    |                                                             |
|                         |    |                        | 6  | Display list                                                |
|                         | 7  | Select task            |    |                                                             |
|                         |    |                        | 8  | Display task                                                |
|                         | 9  | Select task Menu       |    |                                                             |
|                         |    |                        | 10 | Display task Menu                                           |
|                         | 11 | Mark Task as Complete  |    |                                                             |
|                         |    |                        | 12 | Move task to complete list and prompt user to save and exit |
|                         | 13 | Select Save            |    |                                                             |
|                         |    |                        | 14 | Save task in complete list                                  |
|                         | 15 | Select Shutdown        |    |                                                             |
|                         |    |                        | 16 | Log out user shutdown system                                |

| Show Completed Tasks |   | Actions Performed By Actor         |    | Responses From the System                                                |
|----------------------|---|------------------------------------|----|--------------------------------------------------------------------------|
|                      | 1 | Presses log in                     |    |                                                                          |
|                      |   |                                    |  2 | Asks for login info                                                      |
|                      | 3 | Enters login info                  |    |                                                                          |
|                      |   |                                    |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                      | 5 | Picks a list                       |    |                                                                          |
|                      |   |                                    |  6 | Changes to the chosen list                                               |
|                      | 7 | Chooses to display completed tasks |    |                                                                          |
|                      |   |                                    |  8 | Displays Completed Tasks                                                 |
|                      | 9 | Logs out                           |    |                                                                          |
|                      |   |                                    | 10 | Returns to login screen                                                  |

| Move tasks in completed list back to the original list |    | Actions by Actor:                 |    | Response:                                     |
|--------------------------------------------------------|----|-----------------------------------|----|-----------------------------------------------|
|                                                        | 1  | Initiate Program                  |    |                                               |
|                                                        |    |                                   | 2  | Display login screen and prompt login         |
|                                                        | 3  | Enter login information           |    |                                               |
|                                                        |    |                                   | 4  | Verify login information and display use list |
|                                                        | 5  | Select completed list             |    |                                               |
|                                                        |    |                                   | 6  | Display completed list                        |
|                                                        | 7  | Select task                       |    |                                               |
|                                                        |    |                                   | 8  | Display task                                  |
|                                                        | 9  | Select task menu                  |    |                                               |
|                                                        |    |                                   | 10 | Display task menu                             |
|                                                        | 11 | Deselect mark task as as complete |    |                                               |
|                                                        |    |                                   | 12 | Move task back to uncompleted/ original list  |
|                                                        | 13 | Select save                       |    |                                               |
|                                                        |    |                                   | 14 | Save changes                                  |
|                                                        | 15 | Select shutdown                   |    |                                               |
|                                                        |    |                                   | 16 | Log user out and shutdown system              |

| Setting Priority of Tasks |    | Actions Preformed by Actor: |    | Responses from the System:                                                                      |
|---------------------------|----|-----------------------------|----|-------------------------------------------------------------------------------------------------|
|                           | 1  | Press Log in                |    |                                                                                                 |
|                           |    |                             | 2  | Asks for Login info                                                                             |
|                           | 3  | Enters Login Info           |    |                                                                                                 |
|                           |    |                             | 4  | Verifies Login Info, if invalid displays error and goes back to step 2, otherwise display lists |
|                           | 5  | Selects List                |    |                                                                                                 |
|                           |    |                             | 6  | Changes to chosen list                                                                          |
|                           | 7  | Selects a Task              |    |                                                                                                 |
|                           |    |                             | 8  | Changes to chosen Task                                                                          |
|                           | 9  | Selects Change Priority     |    |                                                                                                 |
|                           |    |                             | 10 | Displays Priority Options (Highest, High, Medium, Low)                                          |
|                           | 11 | Selects one of the Options  |    |                                                                                                 |
|                           |    |                             | 12 | Displays Task's new priority                                                                    |
|                           | 13 | Logs out                    |    |                                                                                                 |
|                           |    |                             | 14 | Returns to Login Screen                                                                         |

Subtasks

| Making a Subtask |    | Actions Performed By Actor       |    | Responses From the System                                                |
|------------------|----|----------------------------------|----|--------------------------------------------------------------------------|
|                  |  1 | Presses log in                   |    |                                                                          |
|                  |    |                                  |  2 | Asks for login info                                                      |
|                  |  3 | Enters login info                |    |                                                                          |
|                  |    |                                  |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                  |  5 | Picks a list                     |    |                                                                          |
|                  |    |                                  |  6 | Changes to the chosen list                                               |
|                  |  7 | Chooses a task                   |    |                                                                          |
|                  |    |                                  |  8 | Opens the selected task                                                  |
|                  |  9 | Chooses to create a subtask      |    |                                                                          |
|                  |    |                                  | 10 | Opens the subtask creation menu                                          |
|                  | 11 | Enters the subtask creation info |    |                                                                          |
|                  |    |                                  | 12 | Creates the subtask                                                      |
|                  | 13 | Logs out                         |    |                                                                          |
|                  |    |                                  | 14 |									   |

| Move a Completed SubTask |    | Actions Performed By Actor          |    | Responses From the System                                                |
|--------------------------|----|-------------------------------------|----|--------------------------------------------------------------------------|
|                          |  1 | Presses log in                      |    |                                                                          |
|                          |    |                                     |  2 | Asks for login info                                                      |
|                          |  3 | Enters login info                   |    |                                                                          |
|                          |    |                                     |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                          |  5 | Picks a list                        |    |                                                                          |
|                          |    |                                     |  6 | Changes to the chosen list                                               |
|                          |  7 | Chooses a task                      |    |                                                                          |
|                          |    |                                     |  8 | Changes to the chosen task                                               |
|                          |  9 | Chooses to show completed subtasks  |    |                                                                          |
|                          |    |                                     | 10 | Displays finished subtasks                                               |
|                          | 11 | Chooses to move a completed subtask |    |                                                                          |
|                          |    |                                     | 12 | Moves the chosen subtask back to it's original task                      |
|                          | 13 | Logs out                            |    |                                                                          |
|                          |    |                                     | 14 | Returns to login screen                                                  |

| Duplicate a subtask |    | Actions by Actor:        |    | Response:                             |
|---------------------|----|--------------------------|----|---------------------------------------|
|                     |  1 | Initiate Program         |    |                                       |
|                     |    |                          | 2  | Display login screen and prompt login |
|                     | 3  | Enter login information  |    |                                       |
|                     |    |                          | 4  | Verify information and display        |
|                     | 5  | Select list              |    |                                       |
|                     |    |                          | 6  | Display list                          |
|                     | 7  | Select sublist           |    |                                       |
|                     |    |                          | 8  | Display sublist                       |
|                     | 9  | Select sublist menu      |    |                                       |
|                     |    |                          | 10 | Display sublist menu                  |
|                     | 11 | Select duplicate sublist |    |                                       |
|                     |    |                          | 12 | Duplicate sublist                     |
|                     | 13 | Select save changes      |    |                                       |
|                     |    |                          | 14 | Save changes                          |
|                     | 14 | Log out                  |    |                                       |
|                     |    |                          | 15 | log out and shutdown system           |

| Complete a Subtask |    | Actions Performed By Actor      |    | Responses From the System                                                |
|--------------------|----|---------------------------------|----|--------------------------------------------------------------------------|
|                    |  1 | Presses log in                  |    |                                                                          |
|                    |    |                                 |  2 | Asks for login info                                                      |
|                    |  3 | Enters login info               |    |                                                                          |
|                    |    |                                 |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                    |  5 | Picks a list                    |    |                                                                          |
|                    |    |                                 |  6 | Changes to the chosen list                                               |
|                    |  7 | Chooses a task                  |    |                                                                          |
|                    |    |                                 |  8 | Changes to the chosen task                                               |
|                    |  9 | Chooses a subtask               |    |                                                                          |
|                    |    |                                 | 10 | Changes to the chosen subtask                                            |
|                    | 11 | Chooses to complete the subtask |    |                                                                          |
|                    |    |                                 | 12 | Moves the subtask to the completed subtasks section                      |
|                    | 13 | Logs out                        |    |                                                                          |
|                    |    |                                 | 14 | Returns to login screen                                                  |

Lists

| Adding a List |    | Actions Preformed by Actor: |    | Responses from the System:                                                                                                     |
|---------------|----|-----------------------------|----|--------------------------------------------------------------------------------------------------------------------------------|
|               | 1  | Press Log in                |    |                                                                                                                                |
|               |    |                             | 2  | Asks for Login info                                                                                                            |
|               | 3  | Enters Login Info           |    |                                                                                                                                |
|               |    |                             | 4  | Verifies Login Info, if invalid displays error and goes back to step 2, otherwise display lists                                |
|               | 5  | Select Create List          |    |                                                                                                                                |
|               |    |                             | 6  | Asks for Title                                                                                                                 |
|               | 7  | Inputs Title                |    |                                                                                                                                |
|               |    |                             | 8  | Verifies that Title is not "Today", "Overdue", "Upcoming", or "Completed", if it is display invalid Title and return to step 6 |
|               |    |                             | 9  | Creates and Displays List                                                                                                      |
|               | 10 | Logs out                    |    |                                                                                                                                |
|               |    |                             | 11 | Returns to Login Screen                                                                                                        |

| Removing a List |    | Actions Preformed by Actor: |    | Responses from the System:                                                                                                                |
|-----------------|----|-----------------------------|----|-------------------------------------------------------------------------------------------------------------------------------------------|
|                 | 1  | Press Log in                |    |                                                                                                                                           |
|                 |    |                             | 2  | Asks for Login info                                                                                                                       |
|                 | 3  | Enters Login Info           |    |                                                                                                                                           |
|                 |    |                             | 4  | Verifies Login Info, if invalid displays error and goes back to step 2, otherwise display lists                                           |
|                 | 5  | Selects List                |    |                                                                                                                                           |
|                 |    |                             | 6  | Changes to chosen list                                                                                                                    |
|                 | 7  | Selects Remove List         |    |                                                                                                                                           |
|                 |    |                             | 8  | Verifies that List is not "Today", "Overdue", "Upcoming", or "Completed", if it is display "Cannot remove this List" and return to step 6 |
|                 |    |                             | 9  | Deletes List                                                                                                                              |
|                 | 10 | Logs out                    |    |                                                                                                                                           |
|                 |    |                             | 11 | Returns to Login Screen                                                                                                                   |

| Select a List for Display |   | Actions Performed By Actor              |    | Responses From the System                                                |
|---------------------------|---|-----------------------------------------|----|--------------------------------------------------------------------------|
|                           | 1 | Presses log in                          |    |                                                                          |
|                           |   |                                         |  2 | Asks for login info                                                      |
|                           | 3 | Enters login info                       |    |                                                                          |
|                           |   |                                         |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                           | 5 | Picks a list                            |    |                                                                          |
|                           |   |                                         |  6 | Changes to the chosen list                                               |
|                           | 7 | Chooses to set the list to be displayed |    |                                                                          |
|                           |   |                                         |  8 | Changes the displayed list to the chosen list                            |
|                           | 9 | Logs out                                |    |                                                                          |
|                           |   |                                         | 10 | Returns to login screen                                                  |

Sublist

| Creating a Sub-List |    | Actions Preformed by Actor: |    | Responses from the System:                                                                      |
|---------------------|----|-----------------------------|----|-------------------------------------------------------------------------------------------------|
|                     | 1  | Press Log in                |    |                                                                                                 |
|                     |    |                             | 2  | Asks for Login info                                                                             |
|                     | 3  | Enters Login Info           |    |                                                                                                 |
|                     |    |                             | 4  | Verifies Login Info, if invalid displays error and goes back to step 2, otherwise display lists |
|                     | 5  | Selects List                |    |                                                                                                 |
|                     |    |                             | 6  | Changes to chosen list                                                                          |
|                     | 7  | Selects Create Sub-List     |    |                                                                                                 |
|                     |    |                             | 8  | Asks for Title                                                                                  |
|                     | 9  | Inputs Title                |    |                                                                                                 |
|                     |    |                             | 10 | Creates and Displays Sub-List                                                                   |
|                     | 11 | Logs out                    |    |                                                                                                 |
|                     |    |                             | 12 | Returns to Logins Screen                                                                        |

| Moving a Sub-List |    | Actions Preformed by Actor: |    | Responses from the System:                                                                      |
|-------------------|----|-----------------------------|----|-------------------------------------------------------------------------------------------------|
|                   | 1  | Press Log in                |    |                                                                                                 |
|                   |    |                             | 2  | Asks for Login info                                                                             |
|                   | 3  | Enters Login Info           |    |                                                                                                 |
|                   |    |                             | 4  | Verifies Login Info, if invalid displays error and goes back to step 2, otherwise display lists |
|                   | 5  | Selects List                |    |                                                                                                 |
|                   |    |                             | 6  | Changes to chosen list                                                                          |
|                   | 7  | Selects Sub-List            |    |                                                                                                 |
|                   |    |                             | 8  | Changes to Sub-list                                                                             |
|                   | 9  | Selects Options             |    |                                                                                                 |
|                   |    |                             | 10 | Displays Sub-list Options                                                                       |
|                   | 11 | Selects Move Sub-list        |    |                                                                                                |
|                   |    |                             | 12 | Displays Lists to move Sub-list to                                                              |
|                   | 13 | Selects list to move to     |    |                                                                                                 |
|                   |    |                             | 14 | Moves Sub-list to new list                                                                      |
|                   | 15 | Logs out                    |    |                                                                                                 |
|                   |    |                             | 16 | Returns to Login Screen                                                                         |

| Make a sublist into a list |    | Actions Performed By Actor              |    | Responses From the System                                                |
|----------------------------|----|-----------------------------------------|----|--------------------------------------------------------------------------|
|                            |  1 | Presses log in                          |    |                                                                          |
|                            |    |                                         |  2 | Asks for login info                                                      |
|                            |  3 | Enters login info                       |    |                                                                          |
|                            |    |                                         |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                            |  5 | Picks a list                            |    |                                                                          |
|                            |    |                                         |  6 | Changes to the chosen list                                               |
|                            |  7 | Picks a sublist                         |    |                                                                          |
|                            |    |                                         |  8 | Changes to the chosen sublist                                            |
|                            |  9 | Chooses to make the sublist into a list |    |                                                                          |
|                            |    |                                         | 10 | Changes the sublist into a list                                          |
|                            | 11 | Logs out                                |    |                                                                          |
|                            |    |                                         | 12 | Returns to login screen                                                  |

| Remove a sublist |    | Actions Performed By Actor    |    | Responses From the System                                                |
|------------------|----|-------------------------------|----|--------------------------------------------------------------------------|
|                  |  1 | Presses log in                |    |                                                                          |
|                  |    |                               |  2 | Asks for login info                                                      |
|                  |  3 | Enters login info             |    |                                                                          |
|                  |    |                               |  4 | Checks login info. If invalid, displays an error and goes back to step 2 |
|                  |  5 | Picks a list                  |    |                                                                          |
|                  |    |                               |  6 | Changes to the chosen list                                               |
|                  |  7 | Picks a sublist               |    |                                                                          |
|                  |    |                               |  8 | Changes to the chosen sublist                                            |
|                  |  9 | Chooses to remove the sublist |    |                                                                          |
|                  |    |                               | 10 | Removes the sublist                                                      |
|                  | 11 | Logs out                      |    |                                                                          |
|                  |    |                               | 12 | Returns to login screen                                                  |

Admin

| Admin Password Reset |    | Admin                    |    | System                                         |
|----------------------|--- |----------------------    |--- |-------------------------------------------     |
|                      |  1 | Enter Login info         |    |                                                |
|                      |    |                          |  2 | Verify Login info, display list of users       |
|                      |  3 | select user              |    |                                                |
|                      |    |                          |  4 | Display options                                |
|                      |  5 | Select reset Password    |    |                                                |
|                      |    |                          |  6 | prompt new password                            |
|                      |  7 | Enter new password twice |    |                                                |
|                      |    |                          |  8 | verify passwords match. if so set new password |
|                      |  9 | log out                  |    |                                                |
|                      |    |                          | 10 | save information, log out                      |

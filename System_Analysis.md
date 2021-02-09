|        | Actor                 | System					|
|----    |---------------------  |-----------------------------------------	|
| 1      | Initiate program      |						|
| 2      |                       | Display splash screen/prompt login		|
| 3      | Enter Login info      |						|
| 4      |                       | Verify Login info, display user's lists	|
| 5      | Select list           |						|
| 6      |                       | Display list					|
| 7      | Select task           |						|
| 8      |                       | Display task					|
| 9      | Select label          |						|
| 10     |                       | Show label options				|
| 11     | Select remove label   |						|
| 12     |                       | remove label					|
| 13     | Click shutdown        |						|
| 14     |                       | Save info, logout user, shutdown		|

|        | Actor                         | System					|
|----    |---------------------          |--------------------------------------	|
| 1      | Initiate program              |						|
| 2      |                               | Display splash screen/prompt login     	|
| 3      | Enter Login info              |						|
| 4      |                               | Verify Login info, display user's lists	|
| 5      | Select overdue list           |						|
| 6      |                               | Display overdue list				|
| 7      | Select task                   |						|
| 8      |                               | Display task					|
| 9      | Select reschdule              |						|
| 10     |                               | Display options for reschedule		|
| 11     | Select date to reschedule     |						|
| 12     |                               | Remove from overdue list, set new due date	|
| 13     | Click shutdown                |						|
| 14     |                               | Save info, logout user, shutdown		|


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

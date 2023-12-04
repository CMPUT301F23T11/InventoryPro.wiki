# Sprint 1 (10/24/2023 - 10/30/2023)

**Attendance:** everyone present (lost a team member due to dropping)

**Next Goals**: 
* Highest risk with the most interdependencies is main screen and associated objects like ItemList and DatabaseManager (Issue 7, Issue 1, Issue 5, Issue 4). Decided to get Firebase connectivity in early.
* Additionally do the list total since it can naturally be completed with these (Issue 8).
* Update UML diagram.

**General:**
* Due to schedules, half the team will work Thursday on creating the primitive objects and main screen, the other half will finish off with the add item functionality working by Monday.


# Sprint 2 (10/31/2023 - 11/06/2023)

**Attendance:** everyone present

**Review:**
* Completed the main screen as intended along with the firebase connectivity and list total (Issues 7, 8, 1).
* Partially completed deletion (Issue 5), partially completed editing and viewing items indivisually (Issues 3, 4) needs to be completed by midweek (deemed to be due to midterm season and unavailability of majority of team).
* UML diagram was not started due to insufficient time. Instead we completed the UML diagram during the meeting.

**Next Goals**: 
* Filtering (Issues 18, 17, 15, 14)
* Sorting (Issues 12, 19)
* Google authentication (Issue 2)
* Comment code for Javadocs, update UML diagram.

**General:**
* Items incomplete from the previous week need to be completed by midweek.
* New user stories are due before the next meeting November 7th).
*

# Sprint 3 (11/07/2023 - 11/10/2023)

**Attendance:** everyone present

**Review:**
* Issues 7, 8, 1, 5 - relating to the viewing and operations on objects fully completed.
* Issues 3, 4 - viewing and editing items still in progress (due to midterms/assignments). However, functionally largely completed. Anticipate completion by the end of the next day.
* Issues 18, 17 - filtering by tags, filtering by make incomplete. Retrospectively they required too much prerequisite functionality to be done in 1 sprint. Our UI had seperate screens for creating tags, managing them which needed to be completed before this in order to be able to complete these 2. 
* Issues 12, 14, 15 - sorting, filtering by date, filtering by keywords fully complete.
* Issue 2 - Google authentication and username, fully complete.

**Next Goals**: 
* On track to complete 50% (11/22) of the user stories.
* Add toast messages to incomplete features.
* Improve certain UI issues as requested by client.
* Implement feature requested by the client; sorting and filtering chips to quickly adjust sorting and filtering behaviour.
* Each group member is paired up and tasked with assembling/updating particular documentations required for submission.

**General:**
* Greatly overscoped this sprint. Didn't carefully enough consider what prerequisite functionality was required for particular user stories. Luckily, we are still on track to complete 50% of the user stories regardless.

**Presubmission Update**:
* Completed functionality required for the submission as well as 11/22 of the user stories.
* Server functionality fully implimented. Including good standard for the UI. Overall, we completed most of the riskiest functionality first and have a good foundation to complete the rest of the project on.

# Sprint 4 (11/21/2023 - 11/27/2023)

**Attendance:** everyone present

**Review:**
* Completed midpoint of application, aiming to finish the rest.

**Next Goals**: 
* User created tags, viewing tags (Issues 20, 22, 21)
* Filter by make (Issue 17)
* Adding/deleting images to items - but no database connectivity just yet (Issues 11, 16, 13)
* Scanning barcodes (Issues 10, 6)
* Generalizing the database so that it can synchronize tags as well as items (rather than duplicating a lot of code from the ItemList, trying to use inheritance more).

**General:**
* New user stories are due before the next meeting (28th).

# Sprint 5 (11/28/2023 - 12/03/2023)

**Attendance:** everyone present

**Review:**
* Completed all functionalities related tags (Issues 20-22).
* Filter by make completed (Issue 17).
* Adding images to items are working. URIs are obtained from the gallery/camera requests and displayed. They still need to be stored in firebase. (Issues 11, 16, 13).
* Refactored ItemList/TagList to be based on SynchronizedList<T>. This change in architecture makes it much much easier to add additional synchronize lists/updating data from the database.
* Also noticed that in certain conditions Android can kill your activity, creating a problem since certain things which were supposed to be initialized are no longer. Fixed by forcing the app to restart if it detects null references.

**Next Goals**: 
* Using Firebase Storage for storing images (related to Issues 11, 13, 16).
* Fixing minor bug in scanning barcodes on certain phones (Issues 11, 13).
* Sort by tags, filter by tags (Issue 18, 19).
* Update all the required documentation.

**General:**
* Project is due the coming Monday (4th).

**Pre-submission Update:**
* All stories completed including testing, and updated documentation.
* Added app icon for additional polish.
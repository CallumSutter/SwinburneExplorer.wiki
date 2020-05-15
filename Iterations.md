# Iteration 1: Basic game functionality and movement
Game Controller - Callum  ** - DONE**

GameState - Tahsin **- DONE**

GameResources - Dabin  **- DONE**

Player - Dabin  **- DONE**

Location - Jayden  **- DONE**

Path - Jayden  **- DONE**

IDraw (interface) - Tahsin  **- DONE**

UI - Tahsin  **- DONE**

## Iteration 1 review:
Due to preparation in the design stage of creating the uml diagram and designing what the project will sort of look like in terms of connectivity and what aspects will be needed, the team found it a lot easier to start the project. Everyone was able to successfully create the basis of the classes and connect them all together just fine without any issues. From this iteration the user was able to swap between locations and the console gave feedback that the arrow system was working correctly, but instead of actual photo assets, we just used stock images. However unfortunately we were unable to get automation testing to work as it kept asking for a xml file which none of us had any prior knowledge or couldn't find any way to get it working, however we did follow continuous testing principles and test every function as we went.


**## Iteration 1 retrospective:**


**# What went well?**
By merging constantly to the master branch and everyone pulling, it reduced the amount of merge conflicts we had and saved us a lot of time fixing the others.
Testing as we went allowed us to see what was working and what didn't work, so when we went to connect everything together, it worked  without any issues
By utilizing the uml diagram from the start, everyone had a clear understanding what will be connecting to where and what aspects will be in each class, resulting in easier development of the basic classes. 
By utilizing discord as our means to communicate, everyone has been communicating very strongly and was able to talk about any issues they had come across.

**# What didn't went well?**
Everyone wasted a bit of time trying to get automatic testing to work, in the end we couldn't get it to work and scrapped the idea and just resulted in testing as we went.

**# What could be improved?**
The use of trello wasn't really used this week and could be utilized a lot more during the next iteration to get a better sense of who will be doing what and when they have completed it.



**### Iteration 2: Add assets including photos, sounds, maps and flush out any errors or bugs with basic functionality.**
Building - Tahsin - (Groundwork has been completed. Need further work to be implemented fully)
Improving Game controller functionality - Callum/Jayden ** - DONE**
Classroom - Tahsin (ground work has been completed. Need further work to be implemented fully)
UI- Jayden/Alex (adding arrows and + adding pictures regarding university directions.)  **- DONE**
Map - Alex  **- DONE**


**### Iteration 2 review:**
After reviewing the current state of the game the basic functionality has been included, this means basic navigation around the campus has been implemented and as well access to the map icon and basic UI. We have discovered a few issues that need to be fixed for the next iteration. Firstly, most intersections around key areas such as the train station, and the 2 areas around the ATC building needs to be reworked with better pictures and new pictures being added in. As currently the player either skips past key areas or teleports around corners which can lead the player to become confused. After further discussion a more playable building and classroom should be implemented to enhance gaming and navigation experience. As new students wouldn't really understand where classroom ATC328 is, for example, and therefore an enhanced UI design should be implemented with the objectives of the game to help the user navigate to specific the building. From there the objective of going to classroom ATC328 should be split down to:
Go to building ATC
Go to Floor 3
Go to classroom 28
	
This will help new students enormously, as understanding classroom codes can be very confusing at first, but once broken down can be easily understood. Similarly each building should include basic information about which subjects use this building and what to expect from this building including any disabled toilet access.

Also consistent testing should be included on important aspects to ensure there are no bugs, and a little bit of refactoring should be included to tidy up the code.




**## Iteration 2 retrospective:**
**# What went well?**
Constant merging to the master branch and pulling again made it a lot easier for everyone to keep up to date with everyone elses work and reduced the amount of bugs.
After using trello more effectively we were able to understand clearly who was doing which feature, and were notified when it was completed.
As well the use of communication has been amazing through discord and everyone has been talking about issues and clarifying features.
Since the code was a little bit messy, Dabin refactored it and improved its functionality.

**# What didn't went well?**
Due to all the assets we had a huge waiting time when waiting for the game to launch, and had to fix image size.
 Instead of resizing all the images before putting them into the game, the team started to resize the images in the game by code, which was time consuming and caused a huge load time.



**# What could be improved?**

Continuing refactoring and merging is always helpful and just be carried out through the next iteration as well.
Similarly keep using trello as well to keep an eye on tasks needing to be completed.

Iteration 3: Add quests and objectives. Add any further extended ideas. Flush out any bugs or errors and deliver the final game. 
Objectives- Jayden **- DONE**
Refactoring (improving code functionality and readability) - Alex (still needs to be completed) 
Inclusive testing on multiple locations (checking if it fits well with the current game) -  Callum (done mostly, still needs some work)
Introduce building and classrooms fully - Jayden, Tahsin **- DONE**
Including enter building button on UI - Jayden, Alex **- DONE**
Splash screen Main menu (choose which route to choose) - Jayden **- DONE**
Building information- Alex (needs to be worked in)
Navigation arrow (gray out or hide) - Alex **- DONE**
More photos - Tahsin **- DONE** **(still needs bit more pictures)**
Bug fixes - Everyone **- DONE**

**### Iteration 3 review:**
After discussion with the team and the team leader, we discussed any issues anyone may have had or if anyone had come across any bugs. Callum stated he had found a bug relating to a spelling mistake in the function which made a pathway behind the atc building inaccessible, and was fixed for future use. Afterwards the presentation of the product was shown to the product owner for his input, in which a few issues arose that needed to be fixed. These issues relate to some pathways which when travelling flips the perspective of the user and then shortly afterwards flips again when going forward. This in return makes the user travel both forwards and backwards at the same time which can be disorientating. Similarly a few design issues were seen, especially with the main menu splash screens colour scheme, as it conflicts with the background image and makes it hard to see. As well the location of the text within the textbox in the main menu simply needs to be realigned to fit properly. However from this iteration a lot of progress has been made with some astounding results. This objective system is working as intended, and the use of going into buildings and classrooms to complete these objectives is working and will allow more playability for players. The following are some tasks that has arose that needs to be implemented: 

**More photos to collect:**
Alleyway connecting from train station to main pathway to library. Need to turn left
More pictures while standing still facing multiple directions at intersection pathway after going under the bridge
Need another link picture connecting to the TA and TB building
Big jumps from the outskirts of the uni from under the train bridge towards the library.
Fix the points where you suddenly traveling in reverse then flipping again and traveling in forward.
1 more picture along the grass path.
Another photo to ASGE building

**Splash Screen:** Colour scheme of choosing which location to start needs to be different colour as it conflicts with the background picture. The campus text needs to be realigned to fit in the textbox.

**Bugs fixed:**
Fixed spelling error in code that caused the pathway behind the ATC building to not exist.

**Improvements: **
Needs to add another entrance point to the TD building.
Needs to implement a main menu button to restart the game.

**## Iteration 3 retrospective:**
**# What went well?**
The increase use of trello was extremely helpful in understanding what tasks needs to be completed, by who and when. This allowed a good understanding of the flow of tasks needed to be completed for this iteration.
Discord was also a great tool in helping each other with any issues we had, as Dabin had issues with multiple merge conflicts in his branch and the master branch. Which Dabin proceeded to let everyone know about the issue and how to fix and avoid this from happening again.

**# What didn’t go well?**
Git Bash didn't like some files and stated them as merge conflicts, and when deleting these files and re emerging, they would somehow keep coming back and reintroduce the same merge conflicts.
Continuous Integration tools proved too difficult to use, and we were not able to figure out how to use them to automate testing.

**# What can be improved for next time?**
The use of trello was great before, but using toggle in conjunction with trello can be extremely helpful, this should be used for the next iteration.

**### Iteration 4 bug fixing, improving UI design, improving locations, finalise any documents, prepare for presentation:**

Fix UI buttons (Fix main menu button) - Jayden
Add the starting point for the student car park - Jayden
Add building information - Jake
Add building info UI stuff - Dabin
Create the final documentation including product backlogs, iteration backlogs, and all iteration reviews and retrospectives. Including information about implemented style of development and use of applying this style. - Jake
Add a main menu button that takes you to the main menu - Jayden
Better looking UI and splash screen (Fix UI Colour scheme)
Another entrance point to TD building - Callum
Add more photos with linking issues - Tahsin
Refactoring - Dabin, Jayden
Testing more locations to see if everything is going smoothly - Tahsin
Creating and fixing the wiki - everyone
Page 1 Home: Jayden
Page 2 Assets: Tahsin
Page 3 Existing bugs: (navigation bugs) Tahsin 
Page 4 Game screens and gameplay: Jayden
Page 5 Iterations: Jake
Page 7 UML Diagram: Alex
Page 8 Unimplemented ideas: Jake
Page 9: User interface: Callum
 
Fix any noticeable bugs after completion of Iteration 3

**## Iteration 4 review:**

**## Iteration 4 retrospective:**

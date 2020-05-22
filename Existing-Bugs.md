** Bugs: **

As a result of using test driven development and continuous testing, there are no major functional bugs in our game at this stage. The player has the ability to pick their start location, navigate the campus, enter buildings and classrooms, and complete objectives smoothly.

However, there are instances of what we are referring to as “navigation bugs” within our program. Since our program is stitching together hundreds of pictures of the campus, there are many routes and paths that have to be coded. Within our program, we still have sections or paths that are not clearly coded. The player can still use these paths but it is confusing to someone trying to navigate the campus for the first time. These bugs are caused by confusing perspectives/angles, incorrect order of linked pictures or an insufficient amount of pictures for a certain location. We have been testing the game to remove these bugs wherever possible, but this is a time consuming process as it sometimes entails going on campus to take more photos. 

Below are details of bugs we have discovered in our program. Some of these have been resolved, while others still need to be worked on.


* ATC/EN area extremely confusing to navigate
* AS Navigation confusing, includes heavy backward movement
* ATC Building (Back) : Brought up a white screen when going left.
* WestSide1 and WestSide2 swapped
* AGSE side entrance showed a picture of the front entrance
* toTrain7 location skipped the whole path and went directly to train station
* toTrain13 switches perspective when moving forward
* When leaving the train station, it skipped ahead causing confusion. (**RESOLVED**)
* toLodges path not smooth (**RESOLVED**)
* toTrain15 goes forward to wrong location (**RESOLVED**)
* Pathway to Burwood Rd from beside AMDC confusing (**RESOLVED**)

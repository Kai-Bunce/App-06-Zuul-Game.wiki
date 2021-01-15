Description: This game is based on the classic console based game Colossal Cave Adventure by Will Crowther (1975) and is very simple game. The player has to get to the end goal of getting their car keys which is in one of the rooms scattered around the university. While the player is going to room to room their sanity meter will go down by 5 starting at 50 ending at 0. If the player reaches 0 they lose the game so the goal is to get the car keys and get to the car before the sanity meter reaches 0

Game Requirements: My game consists 5 rooms and is based on the classic Colossal Cave Adventure and the objective is to escape the building using the items which are hidden in the rooms which can be challenging to find. These items must be used to move ahead in the game and to complete the game.

Item List: Car keys, Reception Key, Litre of water, 

![Case Diagram] (https://github.com/Kai-Bunce/App-06-Zuul-Game/blob/main/BlueJ-App06/App06%20Use%20Case.jpg)

![Class Diagram](https://github.com/Kai-Bunce/App-06-Zuul-Game/blob/main/BlueJ-App06/App06%20Classes.jpg)


## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from Outside  | "Go North" from outside | Go to the carpark | Goes to the carpark | Works|    
| 02 | West from Valley | "Go South" from Carpark | Go to outside | Goes to outside | Works |    
| 03 | Go South from Outside | "Go South" from outside | Go to computing lab | Goes to the computing lab |Works|    
| 04 | Go north from computing lab | "Go North" from computing lab | go outside | Goes outside | Works|
| 05 | Go east from Outside | "Go East" from outside | go to the lecture theatre | Goes to the lecture theatre | Works|
| 06 | Go west from lecture theatre | "Go west" from lecture theatre | go outside| Goes outside| Works|
| 07 | Go west from outside |  "Go west" from outside | Goes to the pub | Goes outside | Works|
| 08 | Pickup litre of water | "Pickup" litre of water | Pickup water | Pickups water | Works|
| 09 | Go east from pub | "Go east" from pub | Goes outside | Goes outside | Works|
| 10 | Go south from computing lab | "Go south" from computing lab | Doesn't allow me in as I don't have the key| Doesn't allow me in the room |Works| 
| 11 | Go east from computing lab | "Go east" from computing lab | Goes to the office| Goes to the office | Works|
| 12 | Go east from lecture theatre | "Go east" from lecture theatre | Goes to the gym | Goes to the gym | Works|
| 13 | Pick up reception keys | "Pickup" reception keys | Keys are picked up | Keys are picked up | Works|
| 14 | Go south from computing lab | "Go south" from computing lab | Enters reception | Enters reception | Works|
| 15 | Pick up car keys | "Pickup" car keys | Car keys are picked up | Car keys are picked up | Works|
| 16 | Go west from gym | "Go west" from the gym |go to the lecture theatre | Go to the lecture theatre| Works|
| 17 | Error | "North" from lecture theatre |Error message | Error message| Works|
| 18 | Error | "South" from lecture theatre | Error message | Error message | Works|
| 19 | Error | "West" from lecture theatre | Error message | Error message | Works|
| 20 | Error | "East" from lecture theatre | Error message | Error message | Works|

Evaluation:
I enjoyed making the game and I am happy with how it turned out. However there would of been some areas in which I would of liked to improve upon for example. 1: I would like to go more in-depth in each individual room and make it so they all have something unique and useful to the game as some rooms are barren and only have their general description. 2: Make it more challenging to pickup the items as the player can just walk in the room and pickup the item. 3: More rooms and items, I would like to add more rooms and items that the player can go to and pickup and then use as I feel as having more items would make the game more engaging. 4: Way to check what items the player has at the moment if the player picks up an item they have no way to look at what item they're carrying if they forget so I would like to create an inventory to check on what items they have. 5: Way to drop an item if needed as if the item is picked up it can't be dropped it's permanently in the players inventory.



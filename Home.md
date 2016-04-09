# Welcome to the Battleship wiki!
***

1. 
### Teams 

Game Name: Battleship

Team member: Liew Tze Hau, Wong Sie Nguong, Victor Chin, Isteak Ahamed


### Overview screens and flow
Battleship (also Battleships or Sea Battle) is a guessing game for two players. It is known worldwide as a pencil and paper game which dates from World War I. It was published by various companies as a pad-and-pencil game in the 1930s, and was released as a plastic board game by Milton Bradley in 1967.



### Game Screen and Flow 
![](wiki/images/Flow.png##)


#### Mobile version battleship Games flow
1.  click start games.<br>
![](wiki/images/StartGame1.jpg)
1.  You Need to select either single player or two player. If you want to play multiplayer through online you can select online Multiplayer.<br>
![](wiki/images/Select Player.jpg)
1.  You can select mode either easy, normal and difficult.<br>
![](wiki/images/mode.jpg)
1.  You need to arrange your ship in you area.Then start the game<br>
![](wiki/images/Set Ship.jpg)
1.  After Game end. Player can select Play again or continue.<br>
![](wiki/images/End Game.jpg)

### Gameplay:
1. You get a map of the sea (divided into rows and columns) where you have to place your ships. Similarly your opponent will also get a map of the sea where he/she will place his/her ships.

2. Once the ships are placed, you will be asked if you want to start the match.

3. When you start, the first turn will be given randomly between you or your opponent.

4. The task is to find out where your opponent has placed his or her ship.
 
5. If you correctly guess a row-column coordinate there a part of the ship lies, you get another chance.
 
6. If you are unable to pin point the grid, the turn goes to your opponent.

7. The game will continue until one of you correctly uncover all the ship of the opponent.
 
8. The score will be based on the accuracy of your guess, i.e. the number of accurate guess/number of guess.


![](wiki/images/Battleship_game_board.svg.png) 

### User Interface:
The screens present on Battleship include four grids, two for each player. The grids are in a square shape with 10×10 small squares in the grid. These 10x10 individual squares in the grid are identified by letter and number. On one grid the player arranges ships and records the shots by the opponent. On the other grid the player records his/her own shots.

![](wiki/images/battlegrid.png)
<br/>
The image above shows a typical pen-and-paper version of the game, showing the large "primary" grid and the smaller "tracking" grid.

The in-game interaction of players related to user interface is strongly affected by both the primary and tracking grid. As these grids are marked by letters and numbers which are similar to the x and y coordinates, players can accurately determine a certain grid just by knowing the “coordinates”, eg. G9.

## Assets
Images:

1. Images of different ship's pieces

2. Map

3. Background Image


Audio:

1. Background Sound

2. Start& Finish& Win& Lose game sound

3. Miss hit & hit-ed sound

4. Ship-destroy's sound

## List all files description
1. 1.DeploymentController : This file use to handle deployment input and draw deployment. can get ship then mouse click.
1. 2.DiscoveryController : this file use to handle discovery input.
1. 3.EndingGameController : To handle end game input.
1. 4.GameController : use to handle user input
1. 5.GameLogic- Main
1. 6.GameResources : to load and show font , images , sound  and music.
1. 7.GameState : use to load and save score.
1. 8.MenuController : handle main menu input.
1. 9.UtilityFunctions : thi file use to fraw the field, background and animation.
1. 10.AIHardPlayer： is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship.
1. 11.AIMediumPlayer： is a type of AIPlayer where it will try and destroy a ship if it has found a ship
1. 12.AIOption ： The different AI levels.
1. 13.AIPlayer ：is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
1. 14.AttackResult： gives the result after a shot has been made.
1. 15.BattleShipsGame： controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. 
1. 16.direction： the ship can be oriented.
1. 17.ISeaGrid:defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
1. 18.player : has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.
1. 19.ResultOfAttack： The result of an attack.
1. 20.SeaGrid ：The SeaGrid is the grid upon which the ships are deployed.
1. 21.SeaGridAdapter : allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
1. 22.Ship: all the details about itself.example ,the shipname,size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
1. 23.ShipName :The names of all of the ships in the gam
1. 24.Tile ： knows its location on the grid, if it is a ship and if it has been shot before
1. TileView： The values that are visable for a given tile.

## List of functional issues discovered and documented 
1. src/DeploymentController.vb - Deploying a ship on a certain grid needs to be clicked 3 blocks above the said grid.
2. src/model/AIOption.vb - Selecting a different difficulty level makes no difference to the game-play.
3. src/model/AIMediumPlayer.vb - Doesn't work, AI difficulty stays the same as default after selecting.
4. src/model/AIHardPlayer.vb - Doesn't work, same as 3.
5. src/model/Direction.vb - Difficulty with changing ship directions while placing them, and sometimes cannot even change at all.

## List of any files not being used (if any)
1. src/model/AIHardPlayer.vb - Selecting the hard difficulty does not make the game harder, stays default.
2. src/model/AIMediumPlayer.vb - Selecting the medium difficulty makes no difference to the game-play, same as 1.
3. src/model/AIOption.vb - Since these different difficulties cannot be selected, it makes no difference to the AI gameplay, thus causing this file to be useless.

## Bugs
1. if you want to select a grid, you have to click 3 blocks above that.
2. no ship rotation button.
3. only 2 direction button, there should be 2 more.
4. once you place the ship, the play button does not work.
5. once you start the game, there are not exit or reset button.

## Extension ideas
1. Add rotate button while placing ship
2. Add exit or reset button instead of user press escape button.


<!--From local
![](wiki/images/mybattleship.jpg)
![](wiki/images/BTship.jpg)
![](wiki/images/battleship.jpg)
![](wiki/images/battleshipimage.png) -->
# Documentation of BattleshipGame program

## 1. Functional Issues

- When we are to position our ships, it will not be positioned accurately in the box based on the mouse click. The ship will be positioned with two boxes of margin below the selected box.

- On the screen where we select the position of various ships, an error message "There is already a ship at [2, 5]" will  sometimes show up when the randomize button is clicked.

- On the same screen, the two buttons to adjust the ships' position (horizontal and vertical) do not work well and this is a major functional issue. The ship will be positioned horizontally as default and can only be positioned vertically when down or up key are pressed. Same goes to the left and right keys as the ships will be placed back to horizontal position when they are clicked. 

- Sometimes when the 'play' button is clicked, there will be an error saying "Ship can't fit on board" while removing one of the ships on the board even if all ships are already placed properly on the board.

- While playing the game, the number of shots will still increase even if the boxes that are already attacked are being clicked again.

- When the player has won the game, there is a field required to key in the player's name in 3 letters. The field only displays 2 letters while omitting the first letter, which is also an issue.

- When the player has lost the game, it is supposed to show "YOU LOSE !" message but sometimes it does not show and redirects the player to the home page instead.

- The game no longer shows the player's high score after the player quits the game when the player opens up the game again.


***


## 2. Files and Descriptions

1. DeploymentController.vb
- Controls the player's actions during the deployment phase by handling user input for Deployment phase.

2. DiscoveryController.vb
- Handles input for the Discovery phase. 

3. EndingGameController.vb
- Manage interaction at the end of the game as it draws the end game screen, shows the win or lose state and allows player to access to the end game phase.

4. GameController.vb
- Controls the whole game by putting everything together.

5. GameLogic.vb
- Opens and loads resources of the project.

6. GameResources.vb
- Locates the game resources.

7. GameState.vb
- Shows the state of the gameplay and the actions to player.

8. HighScoreController.vb
- Controls, displays and collects high score data.

9. MenuController.vb
- Controls the menu of the game.

10. UtilityFunctions.vb
- Manages the different interactions of the mouse.

11. AIHardPlayer.vb
- Handles the coding for the AI with high intelligent and theory.

12. AIMediumPlayer.vb
- Handles the coding for the AI with medium intelligent and theory.

13. AIOption.vb
- Displays different AI levels to player for selection.

14. AIPlayer.vb
- Handles the coding for the AI with low intelligent and theory.

15. AttackResult.vb
- Handles the result when player make an attack move.

16. BattleShipsGame.vb
- Controls and load every coding in the Model folder.

17. Direction.vb
- An enumeration of directions.

18. ISeaGrid.vb
- Handles the coding for the interface of their opponent's game grid.

19. Player.vb
- Handles the interactions and moves player can make.

20. ResultOfAttack.vb
- An enumeration of attack results.

21. SeaGrid.vb
- Handles the coding for the interface of the grid of the game which player can make moves on.

22. SeaGridAdapter.vb
- Manages the coding for when the game needs to change between interfaces of the game grid.

23. Ship.vb
- Handles the coding for both player and AI's ships.

24. ShipName.vb
- An enumeration of ship names.

25. Tile.vb
- Handles the coding for each tile in the grid.

26. TileView.vb
- An enumeration of each tile view.

***


## 3. Files not being used

1. battleships/animations/splash.txt

2. battleships/animations/startup.txt

3. battleships/bundles/FileDialog.txt

4. battleships/bundles/splash.txt

5. battleships/panels/FileDialog.txt


***


## 4. VB code to C# code Conversion Tools

Telerik Code Converter by progress allow users to copy their copy and page it on the website and initialize their codes to convert from C# to VB and vice versa.

DeveloperFusion, allows user to convert from C# to VB and vice versa, and many other conversion that provided to the user free online.

Code Translator: Code Translation from VB.NET <-> C# <-> Typescript <-> Java, similar like many other tools provided in the website.

We decided to use Carlosag.net’s code translator which is similar to other tools convertor but Carlosag.net’s code translator is better due to the code translator website allowed user to upload their code file to the website.


## 5. Codings Standards to be Used

A comprehensive coding standard that encompasses all aspects of code construction and, while developers should exercise prudence in its implementation, it should be closely followed. Completed source code should reflect a harmonized style, as if a single developer wrote the code in one session. At the inception of a software project, establish a coding standard to ensure that all developers on the project are working in concert. When the software project will incorporate existing source code, or when performing maintenance upon an existing software system, the coding standard should state how to deal with the existing code base.
Although the primary purpose for conducting code reviews throughout the development life cycle is to identify defects in the code, the reviews can also be used to enforce coding standards in a uniform manner. Adherence to a coding standard can only be feasible when followed throughout the software project from inception to completion. It is not practical, nor is it prudent, to impose a coding standard after the fact.




## 6. TODO, BUG or FIXME Comments

Obvious comments can be found in the following files:
- DeploymentController.vb
- GameController.vb
- MenuController.vb
- UtilityFunctions.vb

***


## 7. Documented Codes and Undocumented Codes

### Files with documented codes

1. DeploymentController.vb
2. DiscoveryController.vb
3. EndingGameController.vb
4. GameController.vb
5. GameResources.vb
6. GameState.vb
7. HighScoreController.vb
8. MenuController.vb
9. UtilityFunctions.vb
10. AIHardPlayer.vb
11. AIMediumPlayer.vb
12. AIOption.vb
13. AIPlayer.vb
14. AttackResult.vb
15. BattleShipsGame.vb
16. Direction.vb
17. ISeaGrid.vb
18. Player.vb
19. ResultOfAttack.vb
20. SeaGrid.vb
21. SeaGridAdapter.vb
22. Ship.vb
23. ShipName.vb
24. Tile.vb
25. TileView.vb

### Files with undocumented codes

1. GameLogic.vb

***


## 8. Tracking Extension Ideas and New features

Ideas and Features
1. Timer feature, having a time limit to the players.
2. Multiplayer online feature, make available online connecting to other players.
3. Multiple visuals for ships.
4. An indication to show the player’s shot.
5. A summary board to show the players which ships had been destroyed.
6. Difference colour for each ships.


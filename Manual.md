# Welcome, adventurer!
Before you are ready to dive into the world of Adventure Dice Game, there are some important things you must know!

Adventure Dice Game is set in a fantasy environment. It takes inspiration from other games like Warhammer and Sid Meier’s Civilization series.

The game revolves around the die, and is highly random. The direction your character moves and the amount of damage it deals is decided by the roll of the die, making each game unique.

To win the game, your character must be the only one left on the board.

If you have not installed your game yet, please refer to the installation manual.

# Starting the game
When the game is started, you are presented with the following screen:  
![Main Menu](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_mainmenu.png)

This is the main menu. On top of the main menu is the logo of our game.

Underneath that is the green button labeled with Play. With this button, you can start the game.

Under the play button is a blue button labeled with Load Game. When this button is pressed you can load a game. More on that later.

The last red button is the Exit button. If this button is pressed, the game is closed.

If you want to start playing Adventure Dice Game, press the green button labeled Play.

# Character screen
After you pressed Play, you are presented with the following screen.  
![Character Selection](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_characterselection.png)

In this screen, you and other players can choose their characters. But before you go on, you need to be familiar with the screen.

On the top left corner is a red button labeled BACK. When this button is pressed, you return to the main menu. On the bottom right corner is a green button labeled START GAME. This button starts the game with all the selected character colors.

On the right side of the screen, you see eight drop down menus. When one of these drop down menus is clicked, you are presented with of eight colors. Later when the game is started, each color you chose on this screen is represented by a character wearing this color.
![Color Selection](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_colorselection.png)

On the left of each drop down menu, there is a text input field. There you can enter your name, but right now the game does not make use of it except for one easter egg.

Keep in mind that this is a multiplayer game. If you try to start the game without selecting a character or only one, nothing will happen.

If you have selected at least two colors, you can press the green button on the bottom left corner to start a new game.

# The game board
This is what you will see after you chose your characters on the character slection screen and started a new game.
![empty Board](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_emptyboard.png)

This is the main game. In this chapter you will get familiar with this screen. Let’s go through it step by step.

On the left side of the screen, there is the menu bar with multiple buttons.

Icon | What it does
---- | -------------
![Die](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_move.png) | This is the die roll button. When you click this button, the compass on the top left corner will spin. When it stops spinning, your character will move to this direction. Note that you will never land on the field that you left a round ago.
![Coin Staple](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_shop.png) | This is the shop button. After you moved a field, you can open the shop and buy an item. After you bought an item, the shop will close. You can buy as many items as you can, but you will have to open the shop again every time.
![Arrows](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_endturn.png) | This is the end turn button. After you made your move and bought what you wanted from the shop, you can and your turn with this button and the next player’s turn starts.
![Floppy](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_save.png) | This is the save button. When you click it, a window pops up. In this window, you can choose the directory and name where you want to save your game locally on your machine.
![Door](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_exit.png) | This is the exit button. By pressing this button, you return to the main menu. If you haven’t saved your game then all progress will be lost.

Next to the menu bar on the top there is a compass. As already mentioned in the description of the roll die button, it shows the player in which direction she or he is moving. This compass is the only animated object in the game as of now.

In the middle there is the most important part of this screen: the playing board. This board is composed of hexagonal fields and its size is 10 by 7. As of right now, every field is empty, except for the ones occupied by the characters. The field on which the character with the current turn is standing is colored red. While moving, your character can reach the boarder of the board. If your character should step over the border, it will appear on the opposite side of the board. Think of the board as a globe, which was flatted down like a map.
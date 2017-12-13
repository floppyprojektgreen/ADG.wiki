# Welcome, adventurer!
Before you are ready to dive into the world of Adventure Dice Game, there are some important things you must know!

Adventure Dice Game is set in a fantasy environment. It takes inspiration from other games like Warhammer and Sid Meier’s Civilization series.

The game revolves around the die, and is highly random. The direction your character moves and the amount of damage it deals is decided by the roll of the die, making each game unique.

To win the game, your character must be the only one left on the board.

# Quickstart

If you just want to know what the different icons in the game mean and for what they are used. There are detailed descriptions for [Icons](https://github.com/floppyprojektgreen/ADG/wiki/Icons), [Fields](https://github.com/floppyprojektgreen/ADG/wiki/Fields) and [Items](https://github.com/floppyprojektgreen/ADG/wiki/Items).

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

On the left side of the screen, there is the menu bar with multiple buttons. For a general overview of what they do please refer to [Icons](https://github.com/floppyprojektgreen/ADG/wiki/Icons).

Icon | What it does
---- | -------------
![Die](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_move.png) | This is the die roll button. When you click this button, the compass on the top left corner will spin. When it stops spinning, your character will move to this direction. Note that you will never land on the field that you left a round ago.
![Coin Staple](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_shop.png) | This is the shop button. After you moved a field, you can open the shop and buy an item. After you bought an item, the shop will close. You can buy as many items as you can, but you will have to open the shop again every time.
![Arrows](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_endturn.png) | This is the end turn button. After you made your move and bought what you wanted from the shop, you can and your turn with this button and the next player’s turn starts.
![Floppy](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_save.png) | This is the save button. When you click it, a window pops up. In this window, you can choose the directory and name where you want to save your game locally on your machine.
![Door](https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_exit.png) | This is the exit button. By pressing this button, you return to the main menu. If you haven’t saved your game then all progress will be lost.

Next to the menu bar on the top there is a compass. As already mentioned in the description of the roll die button, it shows the player in which direction she or he is moving. This compass is the only animated object in the game as of now.

In the middle there is the most important part of this screen: the playing board. This board is composed of hexagonal fields and its size is 10 by 7. As of right now, every field is empty, except for the ones occupied by the characters. The field on which the character with the current turn is standing is colored red. While moving, your character can reach the boarder of the board. If your character should step over the border, it will appear on the opposite side of the board. Think of the board as a globe, which was flatted down like a map.

# The character pop-up
After you made your first turn you will land on an empty field. Every time you land on an empty field, another menu will appear, letting you choose a monster or teleporter which you can place on said field.  
![Field Selection](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_fieldselection.png)

More info for the fields in [Fields](https://github.com/floppyprojektgreen/ADG/wiki/Fields).

# The shop
After your first move, you can open the shop by clicking the shop button.  
![Shop](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_shop.png)

The shop window shows you all the items your character can afford. You can scroll through the shop with your mouse wheel or by dragging the green bar on the right side. Each row represents an item you can buy. A row contains the image, the name and the price of the item. As mentioned above, after you buy an item the shop closes. To buy another item, you will have to open the shop again.

There might not be every item that is in the game available in the shop. For the list of all items look at [Items](https://github.com/floppyprojektgreen/ADG/wiki/Items).

# Battle against a monster
After some time, you may land on a field occupied by a monster. In this event, you will engage a fight against this monster, and the monster attacks first.  
![Monster Battle](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_battle_monster.png)

In this example, the enemy is a skeleton, which is quite weak. It will often miss and if it should hit you, only a small amount of health will be subtracted from your total.

1. This is your character with the color you chose before you started the game.
2. This window represents a weapon you can equip. If you have not equipped any weapon in past battles, this window will show a fist, which means you are unarmed. By clicking on the fist, you can select a weapon which you have bought beforehand in the shop. A weapon will always deal more damage and hit more often.
3. This button is the attack button. By clicking it, you will strike at your enemy. There is a chance that you might miss, therefore dealing zero damage.
4. This part of the combat log is reserved for your battle log. In the battle log, everything you did will be listed there (i.e. you hit for x damage or miss).
5. This is your health bar. Your health is only relevant inside the battle screen. Each hit you take reduces your health, making your health bar shorter. If it reaches the left border, you lose the fight.
   1. By losing a battle, you will be teleported to a random field and you will lose a part of your resources.
   2. After every battle, you get your health back, making you ready for the next battle.
6. This is your enemy.
7. This is the battle log of the enemy. It works the same way as your battle log does.
8. This is the health bar of the enemy.
   1. If the enemy loses all its health, the enemy will disappear from the field.
   2. If the enemy wins, it will remain on the field.

# Battle against a player
In the event where you land on a field already occupied by another character, you will engage in a battle with that player’s character.  
![Character Battle](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_battle_characters.png)

This battle screen is somewhat different than the one with the monster. Both characters are represented on the battle screen, divided by a large section with an arrow. The arrow represents the attack direction. In Illustration 9, the character who attacks next is the orange one on the bottom.

In these battles, if a character reaches zero health, it loses a part of its resources, giving them to the winning character. After that, the loser gets teleported to a random field on the board, while the winner keeps its position.

# The endgame, winning and losing
What is the endgame? The endgame describes a state of the game where all characters are more powerful than they were at the start of the game. Also, the board looks a lot more different. The time needed to reach the endgame can be different from session to session.

At the end of the endgame, the winner and losers are decided.

To win a game, your character must be the last character left on the board, which also means that your character still has some resources left.

If your character reaches zero resources in any point of the game, it will disappear from the board, making your character unplayable.

As mentioned above, you can lose resources by spending them in the shop, placing teleporters and monster on vacant fields and by losing against another player or monster. But you can gain resources by defeating other players and landing on fields with chest, which contain resources.

# Saving and loading a game
To save a game, click the save button (<img src="https://github.com/floppyprojektgreen/ADG/blob/master/resources/texture/hud/menu_save.png" height="20" />). Choose the directory you wish to save your game to, give it a name and click on save.  
![Save Chooser](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_save.png)

You can now quit the game by clicking the exit button.

To load a game, you need to be at the main menu. When you click on the blue button labeled Load Game, a window pops up. Go to the directory with your save file, select it and click open.  
![Load Chooser](https://github.com/floppyprojektgreen/ADG/blob/master/resources/doc/manual_load.png)

After loading the game. The game will return to the state in which you saved it.
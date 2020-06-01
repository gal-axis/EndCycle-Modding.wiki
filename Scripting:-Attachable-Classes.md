You can attach any of your classes to add functionality to the game! In order to do this, simply write "attach" at the beginning of your class file. Depending on what interface or class you extend the game will then treat your class differently.
The following classes can be attached to the game:
[list]
[*] [u][b]GameModeConfig[/b][/u]: Adds a new Game Mode to be selected inside Lobbies
[list]
[*] Attach parameters:
[*] "name" (String, optional): Name of the game mode to be shown in the UI
[*] "offline" (boolean, optional): If true, makes mode available for offline / local multiplayer play
[*] "online" (boolean, optional): If true, makes mode available in online lobbies 
[*] "cpus" (boolean, optional): If true, enables CPUs for the game mode
[*] "battle" (ID): The default battle to select when this game mode is picked
[/list]
[*] [u][b]Attack[/b][/u]: Adds a new type of attack that can be selected inside an AttackShell of a VOC
[*] [u][b]GameScreen[/b][/u]: Adds a screen that can be accessed from the Singleplayer "Extra" menu
[list]
[*] "name" (String): Name of the screen that will be shown inside the Extra menu
[*] "description" (String): A description of the screen's purpose
[/list]
[*] [u][b]BattleEntityListener[/b][/u]: Adds a skill which can be selected when creating BattleEntities
[list]
[*] "name" (String): The name of the skill to be displayed in-game
[*] "description" (String): A short description of what the skill does
[*] "reward" (boolean, optional): If true, makes the skill available as a reward in the BattleCycle mode
[*] "group" (String, optional): Only one skill of the same group can be given to the player as a reward in the BattleCycle mode every run (except when null)
[/list]
[*] [u][b]Modification[/b][/u]: Adds a modification which can be added into any style
[*] [u][b]Script[/b][/u]: Adds a script which can be added to a Campaign Cutscene or Battle
[*] [u][b]GameEventListener[/b][/u]: A general all-purpose listener that hooks into all Game Events
[list]
[*] "system" (String, optional): Name of the game system to make the event listener listen to. Creates the game system if it is not yet present. When left empty, listens to all game systems.
[/list]
[*] [u][b]Object[/b][/u]: If you try to attach an object which has none of the above interfaces or classes implemented or extended, then the game will simply attach an instance of the class to the game. You can use this to make an object which is only created a single time (at the moment the mod is loaded). You can then call the object's values by calling the class name of the object followed by attached. [i]F.e. MyObject.attached.someMethod()[/i]
[/list]
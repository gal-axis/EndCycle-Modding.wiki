To kick things off, let's do something exciting: Create and attach a script to the game!

But what exactly is "attaching", you might ask? Well, if we want to change how things work or add new functionality to EndCycle, we need a way of communicating with the game. This is where script attaching comes in.
When a Revo script extends a certain interface or inherits a specific class, it can be specified as "attached" so the script can become part of the game.
Let's look at a simple example:
[previewimg=18883702;sizeFull,floatLeft;Attaching.PNG][/previewimg]
This Revo script is an attached GameEventListener. The GameEventListener class is extremely powerful: It allows us to listen to every single game event the game issues and hook into any of them we want. In the previous example, we simply listen to whenever a screen is shown and add a white rectangle to the bottom left of the screen!

If we remove the [b]attach[/b] keyword at the beginning of the script and save it, viola! The rectangle will not appear anymore after we enter a new screen.


But enough with the Hello World-like samples. Let's do something exciting: Our very own attack pattern!
In order to add a custom attack pattern, we need to extend the Attack abstract class. So let's start our script with the following (you can replace MyAttack with any other name you can come up with)!

Next, we must call the super constructor with the duration of our attack, and then we simply specify that a projectile should be created in front of the user of the attack when the attack starts:

Finally, in order for a VOC to use that attack pattern we create a new testing VOC, set it to visible and assign it the "MyAttack" attack inside the VOC's AttackShell

Now let's go and buy the VOC in the in-game shop and try it out...
Viola: A projectile spawns in front of us when we use it! Not very polished yet, but you have a custom attack pattern now! Feel free to customize it in any way you want to and have fun!
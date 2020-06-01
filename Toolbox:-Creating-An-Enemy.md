If you want to create a single-player experience inside your mod, you will need some good opponents. Let us show you how to create one!

First your foe needs a cool look. Select a drawable for this.

[previewimg=15373460;sizeOriginal,floatLeft;e (2).png][/previewimg]

As with characters, enemies need a patchwork to hold all of their animations.
So we "Add Battle Meta" and insert all the parameters.
We fill it out with all the images we need.

[previewimg=15373461;sizeOriginal,floatLeft;e (3).png][/previewimg]

Next we create the actual entitity. For this we proceed, like in this image and then adjust all the parameters to whatever we want.

[previewimg=15373462;sizeOriginal,floatLeft;e (4).png][/previewimg]

Now we create the behaviour- the way it moves and attacks - of our entity. 
This will consist of multiple actions.
Start by going to "Battle Entity Action" and adding an action.

[previewimg=15373463;sizeOriginal,floatLeft;e (5).png][/previewimg]

Name this action.

[previewimg=15373465;sizeOriginal,floatLeft;e (6).png][/previewimg]

We add in "Move Data". 
This one will make the enemy jump up the Y-Axis.

[previewimg=15373466;sizeOriginal,floatLeft;e (7).png][/previewimg]


Now we add another "Move Data".
This one will make the enemy use the voc we created in our attack-tutorial and wait 3 seconds before starting the next move.

[previewimg=15373467;sizeOriginal,floatLeft;e (8).png][/previewimg]

We add another move. 
This one makes the enemy go downwards again.

[previewimg=15373468;sizeOriginal,floatLeft;e (9).png][/previewimg]

And now you've succesfully created an enemy!

But you can go a lot complexer with this and - for instance- make your enemy react to certain situations, like getting interrupted! For this we use multiple phases, and connect them with each other.

We add an "Action Change data" which will trigger when the enemy has no more attacks left and go back to our original Phase 1.

We'll add one move, which is a Heal voc use.

We set the "Uses" to 1, meaning that the enemy can only use this attack once during the phase.
Checking the "Reset on change?" mark will reset the uses of the move when the action of the enemy changes.

Additionally we create a new action and check the ignore gauge box. Checking this makes the vocs the enemy uses Lv0 so they can use them anytime automatically

[previewimg=15373765;sizeOriginal,floatLeft;ee9.png][/previewimg]

Now we link the first phase with the second. 
We check the ignore gauge box to make sure the enemy doesn't have to wait to activate the voc during this action either.

Finally, we add a change data, that is triggered when the enemy is interrupted and that switches to the second phase.

[previewimg=15373459;sizeOriginal,floatLeft;e (1).png][/previewimg]

And now we have created an enemy with 2 phases!
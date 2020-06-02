If you want to create a single-player experience inside your mod, you will need some good opponents. Let us show you how to create one!

First your foe needs a cool look. Select a drawable to use for this. Like so:

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127728907/D9944EAAF426A8412DEE57957C0009A1628FFB8A/)

As with characters, enemies need a patchwork to hold all of their animations.
So we "Add Battle Meta" and insert all the parameters.
We fill it out with all the images we need.

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127728920/481B378897A4E15391B672FDFF54607582CDCC77/)

Next we create the actual entity. For this we proceed, like in this image and then adjust all the parameters to whatever we want.

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127728938/D3E73E76CCCE7CC0D6813E9173D74BB68881A5AC/)

Now we create the behavior - the way it moves and attacks - of our entity. 
This will consist of multiple actions.
Start by going to "Battle Entity Action" and adding an action.

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127728949/71F550324207340B76C2D45D01E1A955490A0FDC/)

Name this action.

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127728971/30F945B2D5588AF216EC8CF9B062EF589669997E/)

We add in "Move Data". 
This one will make the enemy jump up the Y-Axis.

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127728988/F3C4CEB2E4AA6DB7E9AD864EA5B3A874FF3AF9CA/)


Now we add another "Move Data".
This one will make the enemy use the VOC we created in our attack-tutorial and wait 3 seconds before starting the next move.

![](https://raw.githubusercontent.com/gal-axis/EndCycle-Modding/master/Wiki%20Images/Toolbox%20-%20Creating%20An%20Enemy/07-AddAnotherMoveData.png)

We add another move. 
This one makes the enemy go downwards again.

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127729019/FE88132A7C933EB1966436DB3CB8C9C78E7B0F9E/)

And now you've successfully created an enemy!

But you can go a lot more complex with this and - for instance- make your enemy react to certain situations, like getting interrupted! For this we use multiple phases, and connect them with each other.

We add an "Action Change data" which will trigger when the enemy has no more attacks left and go back to our original Phase 1.

We'll add one move, which is a Heal VOC use.

We set the "Uses" to 1, meaning that the enemy can only use this attack once during the phase.
Checking the "Reset on change?" mark will reset the uses of the move when the action of the enemy changes.

Additionally we create a new action and check the ignore gauge box. Checking this makes the VOCs the enemy uses Lv0 so they can use them any time automatically:

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127817499/54370E99C818BE66D678775DB6403A41F07ADCA5/)

Now we link the first phase with the second. 
We check the ignore gauge box to make sure the enemy doesn't have to wait to activate the VOC during this action either.

Finally, we add a change data, that is triggered when the enemy is interrupted and that switches to the second phase.

![](https://steamuserimages-a.akamaihd.net/ugc/832512818127728885/0B39871D7DBCE46BC6CBE3F58F6E93356ABBA9F1/)

And now we have created an enemy with 2 phases!
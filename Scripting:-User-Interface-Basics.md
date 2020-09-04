# The Resize method

The UI will be readjusted when the screen changes size. The `resize(boolean landscape, int width, int height)` method gets called by the game engine whenever the screen orientation is flipped (mobile), when the window is resized or when fullscreen mode is toggled. Width equals the new screen width and height is the new screen height. Bear in mind that these values are not the actual resolution but instead the logical one.

# MenuElement

This is the base class that each and every button, container, checkbox and such extend from. It provides a lot of basic universal methods to customize behavior or sizing.
Here is a list of properties each MenuElement has:
* Parent: Which MenuElementGroup holds this MenuElement.
* Anchor: What anchor the MenuElement uses to position itself.
* Anchor H-/V-Align: How the MenuElement is anchored to its anchor. -1 = Left/Bottom of anchor, 0 = Middle, 1 = Right/Top of anchor
* H-/V-Align: How the MenuElement adjusts its own position based on its size. -1 = position is bottom/left, 0 = position is middle, 1 = position is top/right
* Specifies the relative position of the MenuElement. The absolute position is calculated based on its anchor and parent.
* Width / Height: The size of the UI element. Be careful when setting these values, as most they will be changed automatically by the parent MenuElementGroup when the screen resizes.
* Focused: A boolean that specifies if the player has the MenuElement focused with their cursor or controller input
* Enabled: If this is set to false, then the button will not be interactable and have no functionality. Players also won't be able to focus the MenuElement!
* Hidden: If this is set to true, the MenuElement will disappear from view entirely

# MenuElementController

This is a class which controls and dictates how user-input is processed. It builds neighbors between all of its MenuElements in order to know which to select next if a specific direction button is pressed. It also automatically adjusts which MenuElement is focused or unfocused, selected or such.

# MenuScreen

A special type of GameScreen, which is used for pretty much any non-battle screen that primarily only shows UI!

# MenuMessage

A special type of GameScreenMessage which holds a MenuElement and a MenuElementController. Usually, messages with user input will use this class, and it is used for functionality such as the character selection and battle pause message. Every menu message has the following properties:
* MenuElementController: The controller that accepts input from the player and forwards it to the MenuElement
* MenuElement: The element that will be controlled by the MenuElementController, drawn and updated
* MenuDefaultElement: The element that will be selected by default when the MenuMessage pops up

# MenuTable

TBD
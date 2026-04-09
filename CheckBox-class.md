The CheckBox class provides a simple on-screen checkbox with a text label that can be toggled between enabled and disabled states using the mouse.

## Instance Variables:

* ### _package-private float xPos_
This stores the x co-ordinate of the checkbox.

* ### _package-private float yPos_
This stores the y co-ordinate of the checkbox.

* ### _package-private float height_
This stores the height of the checkbox square. In the constructor it is set to 20 pixels so that the checkbox has a fixed square appearance.

* ### _package-private float width_
This stores the width of the checkbox square. It is set equal to the height so that the clickable box remains square.

* ### _package-private int currentColour_
This stores the fill colour currently used for the checkbox box. Its value changes when the checkbox is toggled so that the checked and unchecked states can be shown visually.

* ### _package-private String text_
This stores the label text shown beside the checkbox. It allows the user to see what option the checkbox controls.

* ### _package-private boolean enabled_
This stores the logical state of the checkbox. A value of _true_ indicates that the checkbox is checked and active, while _false_ indicates that it is unchecked.

## Class methods:

* ### _CheckBox(float xPos, float yPos, String text)_

This is the constructor for the CheckBox class. It creates a checkbox at the specified position, stores its label text, sets its dimensions to a fixed 20 by 20 square, initialises its colour to the dark unchecked colour, and sets the checkbox to enabled by default.
Params:  

1. _float xPos_: the x co-ordinate at which the checkbox should be drawn, specified as a _float_.
2. _float yPos_: the y co-ordinate at which the checkbox should be drawn, specified as a _float_.
3. _String text_: the label displayed beside the checkbox, specified as a _String_.

* ### _public void draw()_

This draws the checkbox and its label to the screen. If the checkbox is enabled, it also draws a tick image inside the box so that the checked state is visually obvious.

* ### _public void mouseClicked()_

This handles mouse interaction for the checkbox. If the click occurs inside the checkbox bounds, the method toggles both the fill colour and the _enabled_ boolean so that the checkbox switches between checked and unchecked states.
The Button class provides a simple interactive button that can be drawn to the screen, react visually to mouse hover, and report whether it is currently being clicked.

## Instance Variables:

* ### _private float btnW_
This stores the current width of the button. It is given an initial value, but is also recalculated by _printButton()_ based on the length of the text being displayed so that the button can resize to fit its label.

* ### _private float btnH_
This stores the height of the button.

* ### _private float btnX_
This stores the x co-ordinate of the upper-left corner of the button.

* ### _private float btnY_
This stores the y co-ordinate of the upper-left corner of the button.

* ### _private int strokeColour_
This stores the outline colour currently used when the button is drawn. Its value is updated by _hoverButton()_ so that the border changes depending on whether the mouse is currently positioned over the button.

## Class methods:

* ### _Button(float btnW, float btnH, float btnX, float btnY)_

This is the constructor for the Button class. It creates a Button object with the specified size and screen position by assigning the provided width, height, x-position and y-position to the instance variables.
Params:  

1. _float btnW_: the initial width of the button, specified as a _float_.
2. _float btnH_: the height of the button, specified as a _float_.
3. _float btnX_: the x co-ordinate of the upper-left corner of the button, specified as a _float_.
4. _float btnY_: the y co-ordinate of the upper-left corner of the button, specified as a _float_.

* ### _public void printButton(String text, color fillColor, color textColor)_

This draws the button to the screen using the specified label and colours. Before drawing, it calls _hoverButton()_ to refresh the border colour, and it recalculates the width of the button based on the length of the text so that the label fits neatly inside the button with padding.
Params:  

1. _String text_: the text label to display on the button, specified as a _String_.
2. _color fillColor_: the fill colour used for the body of the button, specified as a _color_.
3. _color textColor_: the colour used to draw the button label, specified as a _color_.

* ### _public void hoverButton()_

This checks whether the mouse cursor is currently inside the button's area. If so, the stroke colour is changed to the lighter stroke colour; otherwise it is changed back to the darker stroke colour.

* ### _public boolean buttonPressed()_

This returns whether the button is currently being clicked. It checks that the mouse is on the button and that Processing's _mousePressed_ flag is true, returning _true_ only when both conditions are satisfied.
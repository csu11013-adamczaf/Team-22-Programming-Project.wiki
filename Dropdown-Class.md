The Dropdown class provides an interactive dropdown menu that can display a selected item, open a list of choices, and map each displayed label to a corresponding column index in the data table.

## Instance Variables:

* ### _public float ddX_
This stores the x co-ordinate of the dropdown menu.

* ### _public float ddY_
This stores the y co-ordinate of the dropdown menu.

* ### _public float ddW_
This stores the width of the dropdown menu.

* ### _private boolean isOpen_
This stores whether the dropdown is currently expanded. When this value is _true_, _printList()_ will draw the list of items underneath the bar; when it is _false_, only the bar itself is shown.

* ### _private int selectedItem_
This stores the index of the item currently selected within the _labels_ array. The selected index is used both for display and for returning the associated table column index via _getSelectedIndex()_.

* ### _private String[] labels_
This stores the visible text labels for each dropdown option. These labels are what the user sees in the dropdown bar and in the opened list.

* ### _private int[] columnIndices_
This stores the table column index that corresponds to each entry in _labels_. It allows the dropdown to display column names while still returning the actual column index.

* ### _private final color COL_BAR_BG_
This stores the default background colour of the dropdown bar.

* ### _private final color COL_BAR_BG_HOVER_
This stores the hover background colour of the dropdown bar.

* ### _private final color COL_LIST_BG_
This stores the default background colour used for the expanded dropdown list.

* ### _private final color COL_LIST_HOVER_
This stores the colour used when the mouse is hovering over a particular item in the expanded list.

* ### _private final color COL_LIST_SEL_
This stores the colour used to highlight the currently selected item inside the expanded list.

* ### _private final color COL_TEXT_
This stores the colour used for all text drawn by the dropdown, including the selected label, the list items and the chevron symbol.

* ### _private final color COL_BORDER_
This stores the outline colour used for the dropdown bar and list.

* ### _private int textSize_
This stores the text size used when drawing dropdown labels. It can be changed using _setTextSize()_.
## Class methods:

* ### _Dropdown(float x, float y, float w, String[] labels, int[] columnIndices)_

This is the constructor for the Dropdown class. It creates a dropdown at the specified position and width, stores the labels to display, and stores the matching column indices that should be returned when the user selects an option.
Params:  

1. _float x_: the x co-ordinate of the dropdown, specified as a _float_.
2. _float y_: the y co-ordinate of the dropdown, specified as a _float_.
3. _float w_: the width of the dropdown, specified as a _float_.
4. _String[] labels_: the array of visible option labels, specified as a _String[]_.
5. _int[] columnIndices_: the array mapping each label to a table column index, specified as an _int[]_.

* ### _public int getSelectedIndex()_

This returns the table column index associated with the currently selected item.

* ### _public String getSelectedLabel()_

This returns the visible label of the currently selected item.

* ### _public boolean isOpen()_

This returns whether the dropdown is currently expanded.

* ### _public void setPosition(float x, float y)_

This updates the screen position of the dropdown. Used when the dropdown needs to move dynamically with another interface element.
Params:  

1. _float x_: the new x co-ordinate of the dropdown, specified as a _float_.
2. _float y_: the new y co-ordinate of the dropdown, specified as a _float_.

* ### _public void printDropdown()_

This draws the closed dropdown bar to the screen, including its background, border, currently selected label and chevron icon. The method also changes the bar colour when the mouse is hovering over it.

* ### _public void printList()_

This draws the expanded dropdown list if the dropdown is currently open. It renders each visible item, applies hover and selection highlighting, and draws divider lines between rows so that the list is easier to read.

* ### _public void mouseClicked()_

This handles mouse interaction for the dropdown. Clicking the bar toggles the list open or closed, and clicking a list item updates _selectedItem_ and closes the dropdown.

* ### _public void setTextSize(int size)_

This changes the text size used by the dropdown when drawing labels.
Params:  

1. _int size_: the text size to use for the dropdown labels, specified as an _int_.

* ### _public void setCellHeight(int size)_

This updates the height of the dropdown bar by assigning a new value to the shared _dropDowncellHeight_ variable.
Params:  

1. _int size_: the new dropdown cell height, specified as an _int_.

## Methods used internally by the class:

* ### _private boolean _hoveringBar()_

This returns whether the mouse pointer is currently inside the dropdown bar. It is used by both drawing and click-handling code to determine whether the bar should react.

* ### _private boolean _hoveringListItem(int i)_

This returns whether the mouse pointer is currently inside of thr specified item in the expanded list. It is used to detect hover highlights and item selection.
Params:  

1. _int i_: the index of the list item whose hover state should be checked, specified as an _int_.

* ### _private String _truncate(String s, float maxWidth)_

This shortens a string and adds an ellipsis if it is too wide to fit inside the available dropdown space.
Params:  

1. _String s_: the string to truncate if necessary, specified as a _String_.
2. _float maxWidth_: the maximum width the text should occupy, specified as a _float_.
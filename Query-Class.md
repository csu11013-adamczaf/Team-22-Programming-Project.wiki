The Query class provides methods for querying the data in tables and return relevant values.

## Instance Variables:
* ### _public int textBoxHeight_
Indicates the height of the text box inside the query box
* ### _public int textBoxWidth_
Indicates the width of the text box inside the query box
* ### _public int boxXPos_
This indicates the x co-ordinate of the upper right corner of the query widget.
* ### _public int boxYPos_
This indicates the y co-ordinate of the upper right corner of the query widget.
* ### _private Table data_
This is the dataset that the query class works on. Any queries applies to an object of type Query will be executed on this table.
* ### _private String userQuery_
This is the text that the user has typed into the search box on the screen. It is used to filter queries.
* ### _private boolean isKeyDepressed_
Indicates whether a keyboard key is currently depressed. Used to ensure only one character is printed per keypress.
* ### _private Dropdown queryDD_
Holds a Dropdown object. This is the dropdown that is used to select which column to filter the data by.


## Class Methods:

* ### _private void _initDropdowns()_
This creates the actual dropdown object that will be used to filter data. It includes all the columns that are present in the default _flights_ tableWidget.

* ### _private String getUserQueryString()_
This method takes in user input from the keyboard and returns it as a string. Every time an alpha numeric key (or ' ', '/', ',', ':') is pressed down, it updates the userQuery instance variable. Pressing backspace removes the last character of a user query.

* ### _public void printQueryBox(float xPos, float yPos, Dropdown dropDown)_
The query box is printed to the screen along with its contents. 
1. _float xPos_: The x co-ordinate of the upper right corner of the query widget.
2. _float yPos_: The y co-ordinate of the upper right corner of the query widget.
2. _Dropdown dropDown_: The dropdown that is used to route queries to a specific column.
The TableWidget class provides a way to output the flight data graphically to the screen.

## Instance Variables:


* ### _public int currentPage_
This indicates the number (starting at 0) of the current page of flight data. Since only a certain amount of flights are displayed per page, this variable controls which flights are enabled. This variable must be controlled by other classes since the TableWidget class doesn't modify this variable, only reads it.

* ### _public int xPos_
This indicates the x co-ordinate of the upper right corner of the table widget.

* ### _private int yPos_
**_This variable should NOT be edited manually._** This indicates the _y_ co-ordinate of the upper right corner of the table widget. This variable is updated dynamically by the printWidget() method. This ensures that the table stays fully on the page regardless of the numbers of flights printed. If the table's y-position is to be changed, modify the _TABLE_Y_OFFSET_ constant found in the TableWidget class which changes the distance of the table from the bottom of the screen.

* ### _private int maxPageNumber_
**_This variable should NOT be edited manually._** This indicates the number of the last page of flight data. An accessor method is provided for retrieving the value outside of the class.

* ### _private Table flightData_
This holds the data from the provided .csv file as a Table. Table is an in-built processing class which allows for .csv data to be read in and placed into a 2D-array-like structure. Processing also provides inbuilt methods for getting/setting data in the table. To access table data, use _objectName.flightData.<var/method>_  
[Processing Table Reference](https://processing.org/reference/Table.html)

* ### _private float tableWidth_
This holds the value of the width of the TableWidget table. An accessor method is provided for retrieving the value outside of the class.

* ### _private float tableHeight_
This holds the value of the height of the TableWidget table. An accessor method is provided for retrieving the value outside of the class.

## Class methods:

* ### _TableWidget(String flightData)_

This is the only constructor available for the class. It creates a TableWidget object with the specified variables. For the "Cancelled" and "Diverted" columns, their values are amended from '1' and '0' to "YES" and "NO". This constructor also sets the table/header fonts used by the table, but these are not editable by any outside class.  
Params:  

1. _String flightData_: the path to the .csv file that stores the data, specified as a _String_.
  


* ### _public void printWidget(int numberOfFlightsToDisplay)_

This outputs a TableWidget with formatted data out to the screen. This method calls to other private methods _printHeader()_ and _printFlights()_ to print the various parts of the widget to the screen.  
Params:  

1. _int numberOfFlightsToDisplay_: the number of flights to be displayed by the table widget at a time, specified as an _int_.
  


* ### _public void printWidget(int numberOfFlightsToDisplay, Button prevButton, Button, nextButton)_

This works similarly to _printWidget()_ but allows for previous/next page buttons to be specified too. The _x-y_ co-ordinates of the specified buttons move with the TableWidget, so if the table is moved, the buttons move too and remain in the same place relative to the table.
Params:  

1. _int numberOfFlightsToDisplay_: the number of flights to be displayed by the table widget at a time, specified as an _int_.
2. _Button prevButton_: the Button object that acts as the "Previous Page" selector, specified as a _Button_.
3. _Button nextButton_: the Button object that acts as the "Next Page" selector, specified as a _Button_.

* ### _public int getMaxPage()_
Returns \<object\>.maxPage

* ### _public float getTableWidth()_
Returns \<object\>.tableWidth

* ### _public float gettableHeight()_
Returns \<object\>.tableHeight

## Methods used internally by the class:


* ### _private void printHeader()_

Prints only the first row of the table (The Header) to the screen and takes in no parameters.  

* ### _private void printFlights(int numberOfResults)_

Prints the specified number of rows of flights to the screen. It iterates through each row and column to print all applicable results. It also conditionally formats the table - If the flight is cancelled, the row is shown in red and if the flight is diverted, the row is shown in yellow. Note that flight cancellations take precedence over diversions. This also prints row dividers in between each row.  
Params: 

1. _int numberOfResults_: the number of flights to be displayed by the table widget at a time, specified as an _int_.

* ### _private int getColumnWidth(int column)_

Returns the width of a column specified between columns 0 and 17 (otherwise a default value is returned).  
Params: 

1. _int column_: the index of the column whose width to return, specified as an _int_.

* ### _private int getColumnOffset(int column)_

Returns the summation of all columns preceding the column passed in. This is used to calculate relative offsets for printing columns to the table. e.g. if the index of the column passed in was 3, the method would return (col0_width+col1_width+col2_width).  
Params: 

1. _int column_: the index of the column whose offset to calculate, specified as an _int_.

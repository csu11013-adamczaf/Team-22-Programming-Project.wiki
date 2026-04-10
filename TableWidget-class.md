The TableWidget class provides a reusable component for displaying flight data in a paginated, formatted table, including header drawing, conditional row colouring, and optional previous/next-page buttons.

## Instance Variables:

* ### _public float xPos_
This indicates the x co-ordinate of the upper-left corner of the table widget.

* ### _private int currentPage_
This stores the zero-based index of the page currently being displayed. It is updated by navigation methods such as _nextPage()_ and _previousPage()_ and controls which rows are printed.

* ### _private float yPos_
This indicates the y co-ordinate of the upper-left corner of the table widget. When _overrideY_ is false in _printWidget()_, this value is calculated automatically so that the table sits neatly above the bottom of the window.

* ### _private int maxPageNumber_
This stores the index of the last available page of flight data. It is calculated in _printWidget()_ based on the number of rows in _flightData_ and the number of flights to display per page.

* ### _private Table flightData_
This holds the underlying flight data as a Processing _Table_. The class reads from this table whenever it needs to draw headers or cell values, and it can be updated using _setData()_ if the table contents change.

* ### _private float tableWidth_
This stores the width of the table widget in pixels. It is recomputed in _updateTableWidth()_ based on the configured column widths and the set of columns currently being printed.

* ### _private float tableHeight_
This stores the height of the table widget in pixels.

* ### _private ArrayList<Integer> columnsToPrint_
This stores the indices of the columns that should currently be displayed. By changing this list via _setColumnsToPrint()_, other parts of the program can show a subset of table columns without modifying the original data.

* ### _private int[] columnWidths_
This array stores the display width allocated to each column. It is used by _getColumnOffset()_ and _updateTableWidth()_ to position cell text and calculate the overall table width.

## Class methods:

* ### _TableWidget(String flightData)_

This constructor creates a new TableWidget by loading flight data from a CSV file. It cleans the data by replacing empty cells with "NO DATA" and converting boolean-like fields in columns 15 and 16 from 0/1 to "NO"/"YES", then initialises the list of printable columns and computes the initial table width.
Params:  

1. _String flightData_: the path to the CSV file containing the flight data, specified as a _String_.

* ### _TableWidget(Table table, float xPos)_

This constructor creates a table widget from an already loaded and cleaned _Table_ object, typically the result of a query. It stores the provided x-position, initialises the set of printable columns and computes the table width without repeating the cleaning steps.
Params:  

1. _Table table_: the preloaded table of flight records, specified as a _Table_.
2. _float xPos_: the x co-ordinate where the table widget should be drawn, specified as a _float_.

* ### _public int getMaxPage()_

Returns \<object\>.maxPageNumber.

* ### _public float getXPos()_

Returns \<object\>.xPos.

* ### _public float getYPos()_

Returns \<object\>.yPos.

* ### _public int getCurrentPage()_

Returns \<object\>.currentPage.

* ### _public float getTableWidth()_

Returns \<object\>.tableWidth.

* ### _public float getTableHeight()_

Returns \<object\>.tableHeight.

* ### _public Table getData()_

Returns the underlying _Table_ instance so that other classes, such as _Graphs_, can read column data without exposing the _flightData_ variable directly.

* ### _public void nextPage()_

This advances the table to the next page of flight results. If the current page is already the last one, it wraps around to page 0 so that navigation cycles through all pages.

* ### _public void previousPage()_

This moves the table to the previous page of flight results. If the current page is already the first one, it wraps around to the last page so that navigation remains continuous.

* ### _public void setCurrentPage(int newPage)_

This sets the current page index directly, provided the new page index lies between 0 and _maxPageNumber_ inclusive. Calls with out-of-range values are ignored.
Params:  

1. _int newPage_: the zero-based page index to display, specified as an _int_.

* ### _public void setXPos(float xPos)_

This sets the x co-ordinate at which the table widget will be drawn. It can be used by other classes to reposition the table horizontally.
Params:  

1. _float xPos_: the new x co-ordinate for the table, specified as a _float_.

* ### _public void setYPos(float yPos)_

This sets the y co-ordinate of the table widget. It is only honoured when _overrideY_ is true in _printWidget()_; otherwise the table manages its own vertical position automatically.
Params:  

1. _float yPos_: the new y co-ordinate for the table, specified as a _float_.

* ### _public void updateTableWidth()_

This recalculates the table width based on the last column in _columnsToPrint_ and its offset. It is called whenever the set of visible columns changes so that the background rectangle and row divider lines remain correctly sized.

* ### _public void setData(Table newData)_

This replaces the internal _flightData_ table with a new one and resets the current page to 0. It is typically used when a new filtered table is produced by a query.
Params:  

1. _Table newData_: the new dataset to display in the widget, specified as a _Table_.

* ### _public void setColumnsToPrint(int[] columns)_

This replaces the list of columns that should be printed with the supplied indices. It converts the incoming array into an _ArrayList<Integer>_ for easier membership tests during drawing.
Params:  

1. _int[] columns_: the indices of the columns that should be visible, specified as an _int[]_.

* ### _public void displayPageNumber(color fillColor, color textColor)_

This draws a small "Page X of Y" box above the top-right corner of the table. It computes the box width from the label text, draws a rounded rectangle background and then centres the text within it using the table font.
Params:  

1. _color fillColor_: the background colour of the page number box, specified as a _color_.
2. _color textColor_: the colour of the page number text, specified as a _color_.

* ### _public void printWidget(int numberOfFlightsToDisplay, boolean overrideY)_

This prints the table header and the current page of flight rows to the screen. It calculates the maximum page index and table height, optionally updates _yPos_, draws the table background card and then calls _printHeader()_ and _printFlights()_ to render the header row and data rows.
Params:  

1. _int numberOfFlightsToDisplay_: the number of flight rows to show per page, specified as an _int_.
2. _boolean overrideY_: whether the caller has manually set _yPos_ and wants to prevent the method from recomputing it, specified as a _boolean_.

* ### _public void printWidget(int numberOfFlightsToDisplay, Button prevButton, Button nextButton, boolean overrideY)_

This works similarly to the simpler _printWidget()_ overload but also positions the previous and next page buttons so that they sit just above the table and move with it. It calls the other _printWidget()_ first, then updates the button positions using the table's current _xPos_ and _yPos_.
Params:  

1. _int numberOfFlightsToDisplay_: the number of flight rows to show per page, specified as an _int_.
2. _Button prevButton_: the button instance used to trigger the previous-page action, specified as a _Button_.
3. _Button nextButton_: the button instance used to trigger the next-page action, specified as a _Button_.
4. _boolean overrideY_: whether to use the existing _yPos_ rather than recalculating it, specified as a _boolean_.

## Methods used internally by the class:

* ### _private void printHeader()_

Prints the header row of the table. It uses the header font and, for each column that is currently in _columnsToPrint_, draws the column title from row 0 of _flightData_ at the appropriate horizontal offset and header padding.

* ### _private void printFlights(int numberOfResults)_

Prints the flight data rows for the current page. It computes the starting row index from _currentPage_, applies conditional colouring and fonts for cancelled and diverted flights, draws the text for each visible column, and draws a subtle divider line under each row.
Params:  

1. _int numberOfResults_: the number of rows to draw for the current page, specified as an _int_.

* ### _private int getColumnOffset(int column)_

Returns the sum of the widths of all printable columns preceding the specified column. This value is used as the x-offset when drawing both header and data text so that each column aligns horizontally.
Params:  

1. _int column_: the column index whose preceding-width sum should be calculated, specified as an _int_.

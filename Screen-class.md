The Screen class acts as a base class for application screens, while the QueryScreen class extends it to provide an interactive flight-search interface with filtering, pagination, checkboxes and graphs.

## Instance Variables:

### Screen

This base class does not define any instance variables.

### QueryScreen

* ### _private Dropdown queryDD_
This stores the dropdown used to choose which flight-data column should be searched. The selected value from this control determines which column _filterFlights()_ examines when applying the user's query.

* ### _private String lastQuery_
This stores the most recent query string that was used to build the filtered results. It is used to detect when the search text has changed so that the table and graphs can be refreshed only when needed.

* ### _private int lastIndex_
This stores the previously selected dropdown column index. It helps the class detect when the user has switched to searching a different field.

* ### _private boolean lastDivertedValue_
This stores the previous state of the diverted checkbox. It is used to determine whether the diverted filter has changed since the last frame.

* ### _private boolean lastCancelledValue_
This stores the previous state of the cancelled checkbox. It is used in the same way as _lastDivertedValue_ so that the filtered results are only rebuilt when necessary.

* ### _private TableWidget queryFlights_
This stores the TableWidget that displays the currently filtered flight records. As the query changes, this widget is replaced with a new one built from the updated filtered table.

* ### _private CheckBox divertedBox_
This stores the checkbox that controls whether diverted flights should be included in the filtered results. Its _enabled_ value is checked inside _filterFlights()_.

* ### _private CheckBox cancelledBox_
This stores the checkbox that controls whether cancelled flights should be included in the filtered results. Like _divertedBox_, it directly affects which rows are copied into the filtered table.

* ### _private Graphs filteredGraphs_
This stores the Graphs object used to visualise the currently filtered flight data. When the filtered table changes, this graph object is updated with the new table data.

* ### _private Table lowerCaseCache_
This stores a copy of the flights Table, but all entries are in lower case. This makes it so that toLowerCase() mustn't be called for each cell filter lookup.


## Class methods:


* ### _public void mousePressed()_  
### _Screen_

This base implementation does nothing. It exists so that subclasses can override _mousePressed()_ and provide screen-specific mouse interaction.

* ### _QueryScreen()_

This is the constructor for the QueryScreen class. It creates the dropdown, initial table widget, lower case table, checkboxes and graph object needed for the query screen, and it also applies an initial horizontal position to the table.

* ### _public void draw()_  

### _Screen_

This base implementation does nothing. It exists so that subclasses can override _draw()_ and provide screen-specific drawing behaviour.

### _QueryScreen_

This draws the full query screen every frame. It checks whether the query text, selected column, or checkbox states have changed; if so it rebuilds the filtered table and updates the graphs, then it draws the table, pagination buttons, graphs, search box, dropdown and checkboxes.

* ### _public Table filterFlights(String sentence, int columnIndex)_

This creates and returns a new table containing only the flights that match the specified search text and satisfy the diverted/cancelled checkbox conditions. It copies the original column structure and header row first, then scans each data row and copies matching rows into the filtered table.
Params:  

1. _String sentence_: the search string to match against the chosen column, specified as a _String_.
2. _int columnIndex_: the index of the data column that should be searched, specified as an _int_.

* ### _public void mousePressed()_

This handles mouse clicks for the interactive controls on the query screen. It forwards clicks to the graph dropdowns, checkboxes and query dropdown, and it also uses the previous and next page buttons to move the table widget between pages.
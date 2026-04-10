The Graphs class provides a collection of interactive chart-drawing methods for flight data, including pie, bar and line charts, together with the dropdown controls needed to choose which columns should be visualised.

## Instance Variables:

* ### _private Table data_
This stores the table currently being graphed. All chart calculations in the class read their values from this table, and the table can be replaced later using _updateData()_.

* ### _private int numberOfRows_
This stores the number of table rows that are expected to be displayed elsewhere in the interface. It is used when calculating the amount of vertical space available for the graph region above the table widget.

* ### _public int graphHeightOffset_
This stores an additional manual offset used when calculating chart height.

* ### _private Dropdown pieCategoryDD_
This stores the dropdown that selects which categorical column should be used for the pie chart. The selected column determines how flights are grouped into pie slices.

* ### _private Dropdown lineCategoryDD_
This stores the dropdown that selects the category column used on the x-axis of the line chart. Each unique value in the chosen column becomes a plotted category.

* ### _private Dropdown lineValueDD_
This stores the dropdown that selects the numeric column whose average values should be plotted in the line chart. It works together with _lineCategoryDD_ to determine the chart data.

* ### _private Dropdown barCategoryDD_
This stores the dropdown that selects the grouping column for the bar chart. Each distinct category becomes a separate bar.

* ### _private Dropdown barValueDD_
This stores the dropdown that selects the numeric column whose average value should be represented by the height of each bar in the bar chart.

## Class methods:

* ### _Graphs(Table data, int numberOfRows)_

This is the constructor for the Graphs class. It stores the provided data table and row count, then calls _initDropdowns()_ so that all chart-selection dropdowns are created from the table headers.
Params:  

1. _Table data_: the table containing the values to be graphed, specified as a _Table_.
2. _int numberOfRows_: the number of table rows used when computing available graph space, specified as an _int_.

* ### _public void printPieChart()_

This calculates category counts for the column selected in _pieCategoryDD_ and draws a pie chart for those counts. It also draws the chart title, dropdown, slice labels and a legend showing the category names, counts and percentages.

* ### _public void printBarChart()_

This calculates the _**average**_ of a selected numeric column for each category in another selected column and draws those averages as a bar chart. It also draws axes, gridlines, labels, dropdowns and numeric value labels above the bars.

* ### _public void printLineChart()_

This calculates the _**average**_ of a selected numeric column for each category in another selected column and draws the resulting values as a line chart. The method also draws gridlines, axes, labels, a filled area beneath the line, point markers and fallback text if there is not enough data to plot a useful line.

* ### _public void updateData(Table newData)_

This replaces the table currently being graphed with a new one. It allows the graph object to continue being used after the query screen changes the filtered results.
Params:  

1. _Table newData_: the new table to use for all future graph calculations, specified as a _Table_.

* ### _public void printDropdownLists()_

This draws the expanded lists for all five chart dropdowns. It is intended to be called after the charts themselves are drawn so that any open dropdown list appears on top of the charts rather than behind them.

* ### _public void mouseClicked()_

This forwards mouse-click handling to all five chart dropdowns. It allows the user to open the dropdowns and change the charted columns.

## Methods used internally by the class:

* ### _private void _initDropdowns()_

This builds the dropdown menus used by the class by reading the relevant categorical and numerical column headers from the table. It prepares one dropdown for the pie chart and two dropdowns each for the bar and line charts.

* ### _private float tableTopY()_

This calculates the y-position of the top of the table region below the graphs. It uses the number of rows being displayed together with layout constants such as _TABLE_Y_OFFSET_, _ROW_HEIGHT_ and _HEADER_HEIGHT_.

* ### _private float chartRegionHeight()_

This calculates how much vertical space is available for the charts. It does this by comparing the graph panel origin with the top of the table and applying the extra _graphHeightOffset_.

* ### _private void _drawPanelBackground(float x, float y, float w, float h)_

This draws the background panel behind an individual chart. It first draws a subtle border panel and then draws a slightly inset fill panel to create a framed effect.
Params:  

1. _float x_: the x co-ordinate of the panel, specified as a _float_.
2. _float y_: the y co-ordinate of the panel, specified as a _float_.
3. _float w_: the width of the panel, specified as a _float_.
4. _float h_: the height of the panel, specified as a _float_.

* ### _private void _drawTitle(String title, float panelX, float panelY, float panelW)_

This draws the title of an individual chart centred along the top of its panel.
Params:  

1. _String title_: the title text to display, specified as a _String_.
2. _float panelX_: the x co-ordinate of the chart panel, specified as a _float_.
3. _float panelY_: the y co-ordinate of the chart panel, specified as a _float_.
4. _float panelW_: the width of the chart panel, specified as a _float_.

* ### _private void _drawPieLegend(String[] categories, java.util.LinkedHashMap<String, Integer> counts, int total, float lx, float ly)_

This draws the legend for the pie chart. For each category it shows a coloured swatch together with a shortened category label, the raw count and the percentage of the total.
Params:  

1. _String[] categories_: the ordered list of category names shown in the pie chart, specified as a _String[]_.
2. _java.util.LinkedHashMap<String, Integer> counts_: the map of category counts used by the pie chart, specified as a _LinkedHashMap_.
3. _int total_: the total number of counted records, specified as an _int_.
4. _float lx_: the x co-ordinate at which the legend should begin, specified as a _float_.
5. _float ly_: the y co-ordinate at which the legend should begin, specified as a _float_.
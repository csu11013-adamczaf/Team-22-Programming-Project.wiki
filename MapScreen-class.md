The MapScreen class extends Screen to display a visual map of flight routes across the United States, with a date dropdown, cached per-date flight data, route arcs, airport markers and legend information.

## Instance Variables:

* ### _private Table data_
This stores the full flight data table used by the map screen.

* ### _private String[] uniqueDates_
This stores the distinct flight dates extracted from the data table. These values are used to populate the date dropdown and to determine which set of flights should be displayed.

* ### _private Dropdown dateDD_
This stores the dropdown used to choose which flight date should currently be visualised on the map. When the selected index changes, the flight cache is rebuilt.

* ### _private PFont mapFont_
This stores the font used for various map labels, including legend text and airport code labels.

* ### _private PFont labelFont_
This stores the font used for the date label that indicates which day's flights are currently being shown.

* ### _private PImage mapImage_
This stores the background map image loaded from _Map.png_. It is drawn behind the route arcs and airport markers.

* ### _private java.util.HashMap<String, float[]> airportCoords_
This stores a lookup table that maps airport IATA codes to latitude/longitude pairs. It is used when converting flight origins and destinations into screen positions.

* ### _private int lastDateIdx_
This stores the index of the date that was last drawn. It is used to detect when the user has selected a new date so that the cached flight data can be rebuilt only when necessary.

* ### _private float[] cachedOriginX_
This stores the projected x co-ordinates of origin airports for the flights currently selected by date.

* ### _private float[] cachedOriginY_
This stores the projected y co-ordinates of origin airports for the flights currently selected by date.

* ### _private float[] cachedDestX_
This stores the projected x co-ordinates of destination airports for the flights currently selected by date.

* ### _private float[] cachedDestY_
This stores the projected y co-ordinates of destination airports for the flights currently selected by date.

* ### _private boolean[] cachedCancelled_
This stores whether each cached flight should be treated as cancelled. It is used to colour route arcs appropriately.

* ### _private boolean[] cachedDiverted_
This stores whether each cached flight should be treated as diverted. It is also used when choosing the colour of route arcs.

* ### _private java.util.HashMap<String, Integer> cachedAirportFlightCount_
This stores the number of times each airport appears in the currently selected date's flights. It is used to scale the size of airport markers on the map.

* ### _private float mapX_
This stores the x co-ordinate of the map drawing area.

* ### _private float mapY_
This stores the y co-ordinate of the map drawing area.

* ### _private float mapW_
This stores the width of the map drawing area.

* ### _private float mapH_
This stores the height of the map drawing area.

* ### _private final color SEA_COLOR_
This stores the blue background colour used behind the map image.

## Class methods:

* ### _MapScreen(Table data, PFont mapFont, PFont labelFont)_

This is the constructor for the MapScreen class. It stores the provided table and fonts, loads the background map image, builds the airport-coordinate lookup table and date dropdown, and then initialises the dimensions of the map drawing area.
Params:  

1. _Table data_: the flight data to display on the map, specified as a _Table_.
2. _PFont mapFont_: the font used for map and legend labels, specified as a _PFont_.
3. _PFont labelFont_: the font used for the selected-date label, specified as a _PFont_.

* ### _public void draw()_

This draws the complete map screen. It rebuilds the cache if the selected date has changed, draws the background image, overlays route arcs and airport markers, draws the legend and date label, and then draws the date dropdown control.

* ### _public void mousePressed()_

This forwards mouse-click handling to the date dropdown so that the user can open the list and change the selected date.

## Methods used internally by the class:

* ### _private float lonToX(float lon)_

This converts a longitude value into an x co-ordinate within the map drawing area using the map's configured longitude bounds.
Params:  

1. _float lon_: the longitude to project, specified as a _float_.

* ### _private float latToY(float lat)_

This converts a latitude value into a y co-ordinate within the map drawing area using the map's configured latitude bounds.
Params:  

1. _float lat_: the latitude to project, specified as a _float_.

* ### _private void _drawFlightArcs()_

This draws curved route lines for the currently cached flights. The arcs are coloured differently for normal, cancelled and diverted flights, and flights without valid coordinates are skipped.

* ### _private void _drawAirportDots()_

This draws markers for airports appearing in the cached data. The marker size depends on how many flights use that airport, and each marker is labelled with the airport's code.

* ### _private void _drawLegend()_

This draws the boxed legend explaining the meaning of the flight colours and the airport-marker size scale.

* ### _private void _drawDateLabel()_

This draws a small label indicating the date currently being displayed on the map.

* ### _private void _buildFlightCache(int dateIdx)_

This rebuilds the cached route coordinates, cancelled/diverted flags and airport frequency counts for the date selected by the given index. It allows the draw loop to use precomputed values rather than repeatedly scanning the full data table each frame.
Params:  

1. _int dateIdx_: the index of the selected date in _uniqueDates_, specified as an _int_.

* ### _private void _buildDateDropdown()_

This extracts all unique flight dates from the data table, builds shortened display labels from them, and uses those labels to create the date dropdown.

* ### _private void _buildAirportCoords()_

This initialises the airport coordinate lookup table by inserting many airport-code-to-latitude/longitude mappings. These values are then used to position origins and destinations on the map.
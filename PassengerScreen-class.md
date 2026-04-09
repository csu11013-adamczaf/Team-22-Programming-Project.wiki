The PassengerScreen class extends Screen to mimic FIDs (Flight Information Displays) with highlighted flights, arrival/departure cards, and separate diverted and cancelled flight tables.

## Instance Variables:

* ### _private Table data_
This stores the flight data used by the passenger screen. It is read when populating the arrival and departure cards shown on the right-hand side of the layout.

* ### _private TableWidget divertedTable_
This stores the table widget used to display diverted flights. It is populated from a filtered query and then configured to show a reduced set of columns in a fixed location.

* ### _private TableWidget cancelledTable_
This stores the table widget used to display cancelled flights. Like _divertedTable_, it is built from filtered query results and positioned lower down the screen.

* ### _private final color BG_DARK_
This stores the dark background colour used as the base colour of the passenger display.

* ### _private final color ACCENT_BLUE_
This stores the accent blue used for highlights, glow effects, route lines and status tags throughout the passenger screen.

* ### _private final color TEXT_MAIN_
This stores the main light text colour used for headings and body text on the dark background.

## Class methods:

* ### _PassengerScreen(Table data)_

This is the constructor for the PassengerScreen class. It stores the provided data table, creates filtered table widgets for diverted and cancelled flights, positions those widgets, limits the columns they display, and draws the initial styled background and grid.
Params:  

1. _Table data_: the table of flight data used by the passenger screen, specified as a _Table_.

* ### _public void draw()_

This draws the full passenger-facing interface. It renders the hero flight section, the arrivals and departures lists, the section headings for the diverted and cancelled tables, and then prints both table widgets to the screen.

## Methods used internally by the class:

* ### _private void _drawBackground()_

This fills the screen with the dark base colour and draws a glow effect using translucent blue circles.

* ### _private void _drawGrid()_

This draws a faint grid overlay across the screen using lightly coloured horizontal and vertical lines. 

* ### _private void _drawHeroFlight()_

This draws the large highlighted flight section on the left side of the screen. It displays the destination text, terminal label, a curved flight path and an animated plane marker moving along that path.

* ### _private void _drawFlightArrivals()_

This draws the right-hand list of upcoming arrivals. It creates a series of cards and fills them with arrival-related flight information taken from the data table.

* ### _private void _drawFlightDepartures()_

This draws the right-hand list of upcoming departures. It works similarly to _drawFlightArrivals()_ but formats each card using departure-oriented flight information from the data table.
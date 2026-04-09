The AirLine_Dashboard file is the main entry point of the application. It defines the global UI constants, creates the shared screen objects and components, loads fonts and data, and controls the high-level application flow such as drawing, mouse handling and switching between screens.

## Instance Variables:

* ### _package-private int dropDowncellHeight_
This stores the current default height used by dropdown controls. Although it is initialised globally, it can be changed later by dropdown objects through _setCellHeight()_ so that different screens can use different dropdown sizes.

* ### _package-private final int DROPDOWN_H_
This stores the standard height of the closed dropdown bar.

* ### _package-private final int DROPDOWN_ITEM_H_
This stores the height of each item inside an opened dropdown list.

* ### _package-private final int DROPDOWN_PADDING_X_
This stores the horizontal padding used when drawing text inside dropdown controls.

* ### _package-private final int DROPDOWN_CHEVRON_W_
This stores the width reserved for the dropdown chevron icon.

* ### _package-private final int DROPDOWN_MAX_ITEMS_
This stores the maximum number of dropdown items that may be shown at once. 

* ### _package-private final float BTN_W_
This stores the default width used when constructing button objects for the application.

* ### _package-private final float BTN_H_
This stores the default height used when constructing button objects for the application.

* ### _package-private final int BUTTON_PADDING_
This stores the horizontal padding used when drawing button text. It is also used when button width is recalculated to fit its label.

* ### _package-private final int ROWS_TO_DISPLAY_
This stores the default number of table rows to show at one time. It is used by screens such as the query screen when printing paginated tables.

* ### _package-private final String[] SCREEN_NAMES_
This stores the names of the application screens shown in the navigation bar. Each entry corresponds to one selectable tab.

* ### _package-private TableWidget flights_
This stores the main flight-data table widget used as a shared source of data throughout the application. It is initialised during setup and then reused by other components and screens.

* ### _package-private Button prevButton_
This stores the button used to move to the previous table page where pagination is supported.

* ### _package-private Button nextButton_
This stores the button used to move to the next table page where pagination is supported.

* ### _package-private Query query_
This stores the Query object responsible for managing the user's text-based search input. It is passed the flight data so that querying can be performed against the loaded dataset.

* ### _package-private QueryScreen queryScreen_
This stores the QueryScreen object for the application's search and graphing screen.

* ### _package-private MapScreen mapScreen_
This stores the MapScreen object for the application's route-map visualisation screen.

* ### _package-private PassengerScreen passengerScreen_
This stores the PassengerScreen object for the passenger-facing display screen.

* ### _package-private Screen currentScreen_
This stores the screen object that is currently active. The main draw loop delegates rendering and input handling to this object.

* ### _package-private int currentScreenIdx_
This stores the index of the screen currently selected in the navigation bar. It is used both for drawing the active tab and for deciding which screen should be displayed.

* ### _package-private PFont navFont_
This stores the font used to draw the navigation bar tab labels.

* ### _package-private PFont navTitleFont_
This stores the font used to draw the main title shown in the navigation bar.

* ### _package-private PFont mapFont_
This stores the font passed into the map screen for airport and legend labels.

* ### _package-private PFont table_TableFont_
This stores the main body font used by table widgets.

* ### _package-private PFont table_TableHeaderFont_
This stores the header font used by table widgets.

* ### _package-private PFont button_ButtonFont_
This stores the font used when drawing button text.

* ### _package-private PFont query_QueryFont_
This stores the standard font used on the query screen.

* ### _package-private PFont query_QueryFontLarge_
This stores the larger font used for larger text on the query screen.

* ### _package-private PFont passenger_PassengerHeaderFont_
This stores the header font used throughout the passenger screen and other title elements.

* ### _package-private PFont dropDown_DropDownFont_
This stores the font used by dropdown controls.

* ### _package-private PImage query_queryTick_
This stores the tick image drawn inside enabled checkboxes on the query screen.

## Class methods:

* ### _void setup()_

This is the one-time initialisation method for the application. It creates the window, sets the frame rate, loads fonts and images, loads the CSV data, constructs the shared widgets and screen objects, and sets the initial screen to the passenger display.

* ### _void draw()_

This is the main draw loop of the application. It clears the background each frame, tells the current screen to draw itself, and then draws the navigation bar on top.

* ### _void mousePressed()_

This handles mouse clicks at application level. It first checks whether a navigation bar tab was clicked and switches screens if so; otherwise it forwards the mouse press to the currently active screen.

## Methods used internally by the file:

* ### _void _drawNavbar()_

This draws the navigation bar across the top of the application window. It renders the background, border, title, tab labels, hover effects and the indicator showing which screen is currently active.

* ### _int _navbarTabAt(float mx, float my)_

This returns the index of the navigation tab currently under the specified mouse co-ordinates, or _-1_ if the co-ordinates are not over any tab. It is used for both hover detection and click handling in the navigation bar.
Params:  

1. _float mx_: the x co-ordinate to test, specified as a _float_.
2. _float my_: the y co-ordinate to test, specified as a _float_.

* ### _void _switchScreen(int idx)_

This changes the application's current screen based on the supplied index. It updates _currentScreenIdx_ and then assigns the matching screen object to _currentScreen_, defaulting back to the passenger screen if the index is unexpected.
Params:  

1. _int idx_: the index of the screen to activate, specified as an _int_.
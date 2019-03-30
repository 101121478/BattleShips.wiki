File: MenuController
Summary: The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

Function: _menuStructure
Summary: The menu structure for the game.

Function: HandleMainMenuInput()
Summary: Handles the processing of user input when the main menu is showing

Function: HandleSetupMenuInput()
Summary: Handles the processing of user input when the main menu is showing

Function: HandleGameMenuInput()
Summary: Handle input in the game menu.

Function: HandleMenuInput(ByVal menu As Integer, ByVal level As Integer, ByVal xOffset As Integer) As Boolean
Summary: Handles input for the specified menu

Function: DrawMainMenu
Summary: Draws the main menu

Function: DrawGameMenu
Summary: Draws the Game menue

Function: DrawSettings
Summary: Draws the setting menu to the screen

Function: DrawButtons(ByVal menu As Integer)
Summary: Draw the buttons associated with a top level menu.

Function: DrawButtons(ByVal menu As Integer, ByVal level As Integer, ByVal xOffset As Integer)
Summary: Draws the menu at the indicated level.

Function: IsMouseOverButton(ByVal button As Integer) As Boolean
Summary: Determined if the mouse is over one of the button in the main menu.

Function: IsMouseOverMenu(ByVal button As Integer, ByVal level As Integer
Summary: Checks if the mouse is over one of the buttons in a menu.

Function: PerformMenuAction(ByVal menu As Integer, ByVal button As Integer)
Summary: A button has been clicked, perform the associated action.

Function: PerformMainMenuAction(ByVal button As Integer)
Summary: The main menu was clicked, perform the button's action.

Function: PerformSetupMenuAction(ByVal button As Integer)
Summary: The setup menu was clicked, perform the button's action.

Function: PerformGameMenuAction(ByVal button As Integer)
Summary: The game menu was clicked, perform the button's action.
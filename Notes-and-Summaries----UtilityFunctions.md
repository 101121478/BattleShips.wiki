File: UtilityFunctions
Summary: This includes a number of utility methods for drawing and interacting with the Mouse.

Function: IsMouseInRectangle(ByVal x As Integer, ByVal y As Integer, ByVal w As Integer, ByVal h As Integer) As Boolean 
Summary: Determines if the mouse is in a given rectangle.

Function: DrawField(ByVal grid As ISeaGrid, ByVal thePlayer As Player, ByVal showShips As Boolean)
Summary: Draws a large field using the grid and the indicated player's ships.

Function: DrawSmallField(ByVal grid As ISeaGrid, ByVal thePlayer As Player)
Summary: Draws a small field, showing the attacks made and the locations of the player's ships

Function: DrawCustomField(ByVal grid As ISeaGrid, ByVal thePlayer As Player, ByVal small As Boolean, ByVal showShips As Boolean, ByVal left As Integer, ByVal top As Integer, ByVal width As Integer, ByVal height As Integer, ByVal cellWidth As Integer, ByVal cellHeight As Integer, ByVal cellGap As Integer)
Summary: Draws the player's grid and ships.

Function: Message()
Summary: The message to display

Function: DrawMessage()
Summary: Draws the message to the screen

Function: DrawBackground()
Summary: Draws the background for the current state of the game
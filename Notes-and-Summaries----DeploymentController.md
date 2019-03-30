File: Deployment Controller
Summary: The deployment controller controls the players actions during the deployment phase

Function: HandleDeploymentInput(Void)
Summary: Handles user input for the Deployment phase of the game.
Remarks: Involves selecting the ships, deloying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment.

Function: DoDeployClick(Void)
Summary: The user has clicked somewhere on the screen, check if its is a deployment and deploy the current ship if that is the case. 
Remarks: If the click is in the grid it deploys to the selected location with the indicated direction.

Function: DrawDeployment(Void)
Summary: Draws the deployment screen showing the field and the ships that the player can deploy.

Function: GetShipMouseIsOver(Void)
Summary: Gets the ship that the mouse is currently over in the selection panel.

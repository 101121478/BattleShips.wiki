File: GameController
Summary: The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

Function: CurrentState(Void)
Summary: Returns the current state of the game, indicating which screen is currently being used.

Function HumanPlayer(Void)
Summary: returns the human player

Function ComputerPlayer(Void)
Summary: returns the computer player

Function StartGame(Void)
Summary: Starts a new game, creates an AI player

Function: EndGame(Void)
Summary: stops interacting with the old game once a new game is started

Function: GridChanged(ByVal sender As Object, ByVal args As EventArgs)
Summary: Listens to the game grids for any changes and redraws the screen when the grids change.

Function: AttackCompleted(ByVal sender As Object, ByVal result As AttackResult)
Summary: Listens for attacks to be completed.
Remarks: Displays a message, plays sound and redraws the screen

Function: EndDeployment(Void)
Summary: Completes the deployment phase of the game and switches to the battle mode (Discovering state)
Remarks: This adds the players to the game as well.

Function: Attack(ByVal row As Integer, ByVal col As Integer)
Summary: Gets the player to attack the indicated row and column.
Remarks: Checks the attack result

Function: AIAttack(Void)
Summary: Gets the AI to attack
Remarks: Checks the attack result

Function: CheckAttackResult(ByVal result As AttackResult)
Summary: Checks the results of the attack and switches to Ending the Game if the result was game over.
Remarks: Gets the AI to attack if the result switched to the AI player.

Function: HandleUserInput(Void)
Summary: Handles user input via Swingame
Remarks: reads all key and mouse inputs

Function: DrawScreen(Void)
Summary: Draws the current state of the game to the screen.
Remarks: What is drawn depends upon the state of the game.

Function: AddNewState(ByVal state As GameState)
Summary: Move the game to a new state. The current state is maintained so that it can be returned to.

Function: SwitchState(ByVal newState As GameState)
Summary: End the current state and add in the new state.

Function: EndCurrentState()
Summary: Ends the current state, returning to the prior state

Function: SetDifficulty(ByVal setting As AIOption)
Summary: Sets the difficulty for the next level of the game.


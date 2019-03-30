File: HighScoreController
Summary: Controls displaying and collecting high score data.

Function: Score
Summary: The score structure is used to keep the name and score of the top players together.

Function: CompareTo(ByVal obj As Object) As Integer
Summary: Allows scores to be compared to facilitate sorting

Function: LoadScores()
Summary: Loads the scores from the highscores text file.
Remarks: Format 
# (= number of scores)
NNNSSS (name = n, score = s)

Function: SaveScores()
Summary: Saves the scores to highscores text file

Function: DrawHighScores
Summary: Draws high scores to the screen.

Function: HandleHighScoreInput()
Summary: Handles the user input during the top score screen.

Function: ReadHighScore
Summary: Read the user's name for their highscore


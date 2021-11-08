<h1 align = "center">Functions we used</h1>
<br><br><br>
<table border = "1px solid black" align="center">
<tr>
<th>Function Name</th>
<th>Type of function</th>
<th>Purpose</th>
</tr>

<tr>
<td>menu(int counter)</td>
<td>void</td>
<td>Displays the menu</td>
</tr>

<tr>
<td>menuInput()</td>
<td>bool</td>
<td>Asks the user what if he want to play or to view the other functionalities</td>
</tr>

<tr>
<td>displaySettingsMenu(int counter)</td>
<td>void</td>
<td>Display settings menu</td>
</tr>

<tr>
<td>displaySettingsMenuInput(char* player, char* trace, char* enemy, char* wall)</td>
<td>void</td>
<td>Asks the user if he wants to change the game settings</td>
</tr>

<tr>
<td>displayNightMessage(int night)</td>
<td>void</td>
<td>Display on which night you're playing</td>
</tr>

<tr>
<td>displayHowToPlay()</td>
<td>void</td>
<td>Display rules</td>
</tr>

<tr>
<td>endGameLabel()</td>
<td>bool</td>
<td>Displays “TO BE CONTINUE”, when the player finishes the game</td>
</tr>


<tr>
<td>gameOver(int counter) </td>
<td>void</td>
<td>Displays the menu when you lose the game</td>
</tr>

<tr>
<td>gameOverInput()</td>
<td>void</td>
<td>Asks the user if he wants to play again or to go back to the menu</td>
</tr>

<tr>
<td>resetMaze (char* maze[], int width, int height, char wall)</td>
<td>void</td>
<td>Resets the maze for it to be drawn again next level</td>
</tr>

<tr>
<td>isInPath (int x, int y, int width, int height)</td>
<td>int</td>
<td>Checks if the maze drawing function is in the width and the height of the maze</td>
</tr>

<tr>
<td>generatePath (int x, int y, char* maze[], int width, int height, char wall)</td>
<td>void</td>
<td>Draws the maze</td>
</tr>

<tr>
<td>generateMaze( char* maze[], int width, int height, char wall)</td>
<td>void</td>
<td>Initializes a dynamic array with the drawn maze</td>
</tr>

<tr>
<td>runGame (char player, char enemy, char trace, char wall, int night)</td>
<td>bool</td>
<td>Runs the game</td>
</tr>

<tr>
<td>checkIfPossibleEnemyMove (int direction, char* maze[], int width, int height, int yEnemyPos, int xEnemyPos, char wall)</td>
<td>int</td>
<td>Checks if the enemy can go in the certain direction</td>
</tr>


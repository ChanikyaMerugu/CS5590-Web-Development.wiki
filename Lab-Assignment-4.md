                                                 # Lab Assignment 4

Tetris is a pretty easy game to implement, just a simple html file with some inline css/javascript. 

The only tricky part is dealing with rotation of the 7 tetrominoes. 
You could try to do mathematical rotations at run time, but you will quickly discover that some of the pieces rotate around a central block (j, l, s, t and z), whilst others rotate around a point between blocks (i and o).
You could special case the 2 different behaviors, or you could accept the fact that Tetris is hard-coded to always have 7 pieces with 4 rotations and simply hard code all 28 patterns in advance. 
You can avoid other special case code if you assume that all pieces are, conceptually, laid out on a 4x4 grid, where each cell is either occupied or not.
Interestingly 4x4 = 16, and ‘occupied or not’ = 1 or 0. 
That sounds like we can represent each pattern as a simple 16 bit integer to define exactly how we want each piece to rotate

Here is the screenshot of the game.

![](https://github.com/ChanikyaMerugu/CS5590-Web-Development/blob/master/Assignment-4%20WEB/Documentation/Tetris.PNG)

Playing the Game :
Having defined our data structures, setup our constants and variables, provided our getters and setters, started a game loop and handled keyboard input, we can now look at the logic that implements the Tetris game mechanics:
The update loop consists of handling the next user action, and if the time accumulated is greater than some variable (based on the number of completed rows), then we drop the current piece by 1 row:




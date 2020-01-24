This class responsbole to create the GUI of the game. (paint the graph, fruit and robot, init the windows game and more)
## Functions
1. main - a simpel main functions that create new variable from type MyGameGUI and call to the default constructor.
2. MyGameGUI - default constructor that call to INIT() function.
3. init - function that initalize the windows of the game.
4. paint - paint the game including: nodes, edges, fruits.
5. drawAutoRobots - this functions decide where to put the robot in auto game in the begining of the game. 
   At first he iter on all the fruit in the game and enter them to temperry arraylist.
   If the list is empty he put the robot on random nodes. else he iter on the number of robot, and each time take the 
  first fruit from the list and put the robot in order the type of the fruit. Each robot add to the robot list and in the 
  end the veraible PaintRobots change to true. that when we enter to the paint functions we will paint the robot too. 
6. scale - This function is a math Calculating for scale the items we paint. 
7. getMinX, getMaxX, getMinY, getMaxY - The function Calculating Max or Min Node.
8. chooseScenario - 
9. calcScore - calculate the score of the game during the game. And paint the score and the move on the screen.
10. getLevel - get the level of the game.
11. findFruitEdge-
12. scale- 
13. moveRrobot - 
14. customSleep -
15. run - 
16. addManualRobots - 
17. timer - 
18. mouseClicked -
19. nextNode -  
 
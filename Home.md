Welcome to the Pacman wiki!
In this page, we will explain how the autometic system plays against the server.
First of all, the system has to deal with the following:
1. No boxes in the frame.
2. There are boxes.
3. Escaping the ghosts.

Our algorithm works like this - it checks if there are boxes:
If there aren't any -  greedy algorithm - chases the closest fruit each time.
If there are boxes - uses Dijkstra's algorithm:
This algorithm takes an inputs of points: Start point, target point, boxes            
edge points. Then, it calculates the shortest path from the start point to        
the target point, without touching the boxes. 

So, our algorithm will use Dijkstra's algorithm like this: 
Run in a for loop on the fruits, and each time will call the Dijkstra's algorithm
such that it will bring him the closet point of the fruit to the player's current location. It will calculate the shortest path between the player and this fruit.
In case there aren't any boxes in this path, the player will go straight to the fruit. If there are boxes in the path, it will bypass the box untill he reaches the target.


 
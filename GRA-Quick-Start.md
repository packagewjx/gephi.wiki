Before using our algorithm, you need to open or create a graph. After that, the main GUI should like this.
[[https://github.com/packagewjx/gehi/blob/main/assets/step1.png|alt=octocat]]
First, our algorithm needs the result of Modularity Algorithm. Follow the instruction in the pictures.
[[https://github.com/packagewjx/gehi/blob/main/assets/step2.png|alt=octocat]]
After a while, it should stop and pop up an `HTML Report` window.
Choose 'Fruchterman Reingold' from the drop-down list of Layout, located at the left-bottom corner. And you should see this.
[[https://github.com/packagewjx/gehi/blob/main/assets/step3.png|alt=octocat]]

Click Run to start the algorithm. GRA should be enabled when the Community Detection option is on.

## Meaning of the parameters

| Parameters | Meaning | Tuning Tips |
|----------|-------|-------|
| Area | The relative size of this graph | Large value makes a large graph shows more details but harder to view the whole graph. A small value produces a dense graph but loses details.|
| Gravity | The intensity of the force that drags all nodes towards the center of the graph | Set to 0 to turn off gravity. Large value makes nodes move closer towards the center and sometimes makes them collide with each other.|
| Speed |Speed the nodes move|Large value helps the algorithm to converge faster, but also causes nodes jumping back and forth.|
| Alpha | The weight of the force between nodes of different communities | Large value makes communities closer to each other. Small value makes communities far away from each other.|
| Community Detection | Toggle GRA On and Off (meaning whether or not to use the result of Modularity)||
| Approximate | Whether or not to use approximation, meaning that nodes from one community will be simplified as a single node|Use it when the graph is very large and takes a long time to run.|
| Community Attaction| Whether or not to add an extra force to drag nodes towards the center of its community | Sometimes some nodes will go far away and cannot move to its community because the repulsive force is large. Use this to fix this.|

Tips: you can change the parameters on the fly.
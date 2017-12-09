# Floor Planning using Greedy Concept and Particle Search Optimization Algorithm

### Algorithm:
``` 
   Sort blocks in descending order of sizes
   Set value of N # no of top best states to be explored
   Set value of n # no of blocks 
   Place the first block at (0,0)
   Use Particle Search Optimization to find top  N best positions for the second block.
   # topNGlobalBestPositions is initialized with N best positions found for the second block.  
   For each block i (2...n):
	initialize tempTopNBestPositions (linked hashmap) of size N with empty position objects
	initialize temp_ptr = 0
	For j=1 to N:
		Block[i-1].position = topNGlobalBestPositions[j].pos
		Use Particle Search Optimization algorithm to find top N local best positions for block[i]
		For k=1 to N:
			If temp_ptr < N:
				tempTopNBestPositions[temp_ptr] = new Position()
				tempTopNBestPositions[temp_ptr].pos = block[i].topNLocalBestPositions[k].pos
				tempTopNBestPositions[temp_ptr].fitness = block[i].topNLocalBestPositions[k].fitness
				Increment temp_ptr by 1
			Else:
				If block[i].topNLocalBestPositions[k].fitness > tempTopNBestPositions[1].fitness:
					Remove tempTopNBestPosition[N]
					Add block[i].topNLocalBestPositions[k] to the front of tempTopNBestPositions
				Else if block[i].topNLocalBestPositions[k].fitness < tempTopNBestPositions[1].fitness and block[i].topNLocalBestPositions[k].fitness > tempTopNBestPositions[N].fitness:
					Remove tempTopNBestPosition[N]
					Add block[i].topNLocalBestPositions[k] to tempTopNBestPositions at the correct position depending on fitness value
				Else:
					do nothing
	set topNGlobalBestPositions = tempTopNBestPosition

```
### Sample 2D floorplans created by the algorithm

![](https://github.com/elitalobo/FloorPlanningArea_Minimization_Algorithm/blob/master/images/2DFloorplan.png)
![](https://github.com/elitalobo/FloorPlanningArea_Minimization_Algorithm/blob/master/images/test20.png)
![](https://github.com/elitalobo/FloorPlanningArea_Minimization_Algorithm/blob/master/images/test9th0.png)
![](https://github.com/elitalobo/FloorPlanningArea_Minimization_Algorithm/blob/master/images/testing0.png)

### Sample 3D floorplan created by the algorithm

![](https://github.com/elitalobo/FloorPlanningArea_Minimization_Algorithm/blob/master/images/3d_floorplan.png)

### Dead Area Percentage Plot

![](https://github.com/elitalobo/FloorPlanningArea_Minimization_Algorithm/blob/master/images/dead_area_percent_plot.png)

# Random Walk Simulation Project
## Documentation
### Deim Dávid (CW2DKK) & Henrieta Horváth (CWKQJB)
## Task 1 - Simulating the motion
It simulates the nearest-neighbour random walks, for multiple walkers in 2D and 3D. It stores and tracks the full trajectory for later analysis. 
The lattice motion function 
* At each step moves one unit in a uniformly random possible direction in the corresponding dimension.
* It draws the random direction indices with seeded random number generator. 
* Converts indices into displacement vectors, it sums them so it gets the position.
* Returns an array of every walker’s position at every step and prefixed with the origin.

## Task 2 - Investigating the expected distance
Investigation of expected distance from the origin after n steps for lattice motion and comparing it to the theory. The theoretical expected distance function for the lattice motion in 2D is: 

E[R_n]=√(πn/4)

 and in 3D is:
 
E[R_n]=√(8n/3π)

This gives a theoretical curve and the root mean square error is proportinal to √n. Another empirical expected distance function averages the random walker distances and returns standard error. Curves match within the error band.

## Task 3 - Visualization of the lattice motion
This task produces static visualization of the trajectories and spatial densities in form of heat maps for the simulated walkers. The dimension of the visualization can be manually set. The positions array is used for storing.
*	Trajectory Plots: In 2D the plots show the path of N walkers. In 3D, it plots the paths of the N walkers in a 3D axis position plot.
*	Density heatmaps: The 2D histograms of all the visited points are calculated to show the spatial density.
    *	In 2D, it makes 2 heatmaps, a linear version that is a simple heat map and a log-scale version, that highlights the unvisited cells for comparison and better visuals.
    *	In 3D, it generates 3 seperate log-scale heatmaps for each coordinate pair (x-y, x-z, y-z).

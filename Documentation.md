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
    
## Task 4 - Probability distribution
This task simulates random walks on 2D and 3D lattices to determine the probability distribution of ending distance k from the origin, then fits and visualizes the theoretical distribution.
* 	The end_dist function simulates N=10^6 walkers and 10^4 steps for each walker both for 2D and for 3D, using multinomial sampling. It computes the net displacement per axis and returns to the origin with Manhattan distance k.
* The pmf function calculates the empirical probability distribution of being k steps away. It filters by parity to account for lattice constraints where distances can only change by steps of 2.
* The distribution fits the non-zero empirical distances against the theoretical continuous distributions. The Rayleigh distribution for 2D and a Maxwell distribution for 3D with location parameter fixed at zero. The fitted PDF is scaled by 2 to match the parity spacing.
* The empirical probability distribution is plotted alongside the theoretical distribution for both 2D and 3D.  

## Task 5 - Average step-direction over time, plot, attempted smoothing
This task computes, smoothes and visualizes the average step direction over time for both both 2D and 3D random walks. The positions2 and positions3 arrays are used to extract the individual step vectors.
*  The ind_steps2 computes individual displacement steps along each axis and avg_dir2 takes the mean across walkers at each time step.
* 	The smooth_avg_dir2 applies a 1D Gaussian filter with σ=15 along the time axis to supress fluctuations and reveal the underlying trends.

Plots:
*  Combined plots for raw and smoothed average step directions for all coordinates on a single plot over the time range.
*  Generates seperated subplots for each coordinate axis to allow individual inspection.

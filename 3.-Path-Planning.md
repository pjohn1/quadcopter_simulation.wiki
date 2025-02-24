# Discretizing the Map

To utilize path planning, the map has to be discretized in a way such that path planning is feasible. To do this, I converted the 3D object file to a PCD file using an online converter. Then, I programmed an algorithm that works like this:

for each pointcloud point:
1. Check if it is located in an obstacle boundary and, if so, set the minimum z value to the top of that obstacle
2. Check if there is a point above a given point and, if so, set that point as the minimum z value
3. Once the above conditions are checked, there should be no points between min_z and max height so trace upwards until max height

This creates a grid of approximately 860k points at 1.0m resolution. Thus, path planning must be incredibly efficient.

# A* algorithm

I used a traditional A* algorithm with euclidean distance as my heuristic. This heuristic underestimates the cost to goal and the distance between each node and is therefore consistent and admissible.

# KDTree Usage

The bottleneck of an A* matrix is ensuring that each neighbor is on the grid and within bounds. Using matrix operations, this function can be on the order of O(n*m) where n is the size of the points matrix and m is the number of neighbors. This is incredibly slow for high point counts.

On the other hand, a KDTree is built prior to search. KDTrees are incredibly efficient at distance searching as they split by the median value and search subtrees as opposed to entire matrices. Someone much smarter than me probably actually understands the inner-workings of them, but I just know how to implement it using a library.

With a balanced tree, this search has an average time complexity of O(log(n)) which is much more desirable for this search and, quite frankly, makes path planning feasible.

# Metrics

one day I will add metrics...

# Controlling with Path Planning

The control structure is able to remain the same. Now, rather than publishing a clicked point, I publish the closest path point. I assume that once the quadcopter gets within a desired distance of the path point, the next path point can be published. In essence, the quadcopter only knows about each path point at a given time and treats each point as the "goal" which is why it has an oscillatory behavior where it slows down when getting to a point then speeds up when the next point is published.

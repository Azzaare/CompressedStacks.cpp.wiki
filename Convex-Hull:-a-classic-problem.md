## Problem description
The convex hull is the smallest convex set that encloses all of the points of a given a list of points. Please check [Wikipedia](https://en.wikipedia.org/wiki/Convex_hull) or other resources for more details.

Here, we assume that the points are in the plan (2D space) and sorted in increasing values of their x-coordinate.

## Instance generator
An instance generator is provided as `examples/convexhull/generateInputConvexHull.cpp`. If the provided CMake file `CMakeLists.txt` is used as described in the [Installation (Build)](https://github.com/Azzaare/CompressedStacks.cpp/wiki/Installation-(Build)) page, an executable to generate Convex Hull instances will be built.

The `generateInputConvexHull` executable can be called as follows.
```
generateInputConvexHull here comes Yago's example
```
Where ... are this that and such.


## Basic usage
If we suppose the path to the previous generated instance is stored in the variable `filePath`, then a simple utilization of the library would be as such:

```cpp
// Create the StackAlgo object and its associated stack to compute a Convex Hull
Instance convexHull(filePath);
// Actually computes the Convex Hull
convexHull.run();
// Print the actual state of the stack at the end of the algorithm
convexHull.println();
```
## Experimental results
Here come the results additional to the one we provide in the article and that do not fit such as tables or additional plots. Yago, it is for you again.
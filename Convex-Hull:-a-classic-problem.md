## Problem description
The convex hull is the smallest convex set that encloses all of the points of a given a list of points. Please check [Wikipedia](https://en.wikipedia.org/wiki/Convex_hull) or other resources for more details.

Here, we assume that the points are in the plan (2D space) and sorted in increasing values of their x-coordinate.

## Instance generator
An instance generator is provided as `examples/convexhull/generateInputConvexHull.cpp`. If the provided CMake file `CMakeLists.txt` is used as described in the [Installation (Build)](https://github.com/Azzaare/CompressedStacks.cpp/wiki/Installation-(Build)) page, an executable to generate Convex Hull instances will be built.

The `generateInputTestRun` executable can be called as follows. The random values indicates the minimum and maximum coordinates of the randoms points generated.
```bash
path_to_executable/generateInputConvexHull path_to_file/file_name stacktype size space rand_min rand_max
```

Specific examples can be generated as follows.
```bash
// Convex hull:  for point with min=3.5 and max=74  (n=1000, p=50)
path_to_executable/generateInputConvexHull path_to_file/file_name 1 1000 50 3.5 74
```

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

### Example with command line
One instance is available in this repository for the ConvexHull problem. It can be executed as easily as
```bash
// We assume the user is at the root directory of the library
build_directory/convexhull8 examples/convexhull/instances/testFileConvexHull1000p50.txt
```
The source code it's easy to understand and lightweight! Here you'll find a summary about how the project is structured, but every `.cpp` file contains comments and explanations of each functions. All the source code is located in the `/src` directory.

If you want to add a new sorting algorithm [here](https://github.com/alesbe/sorting-visualizer/wiki/How-to-add-a-new-sorting-algorithm) you can find a wiki page that explains that without needing to understand the whole code base. Let's dive in!

## Summary
- **`main.cpp`**: Main function containing the main loop.
- **`SortController.h / SortController.cpp`**: Class to manage the vector that will be sorted and the methods related to it.
- **`Sortable.h / Sortable.cpp`**: Class to create the objects that will compose the vector (managed by `SortController`).
- **`SortAlgorithms.h / SortAlgorithms.cpp`**: Sorting algorithms.
- **`Utils.h / Utils.cpp`**: Utility functions.

## Threads
The visualizer runs in two different threads, one that sorts the vector and the main one, that draws the elements on screen, that way the program runs smooth and non-blocking!

The sorting thread is started in detached mode in `main.cpp`:
```cpp
sortingThread = std::thread(&SortController::startSort, &sortController, sortType);
```
It runs the `startSort()` function, and finishes when the vector is sorted or the algorithm is manually stopped.

**🚧 Wiki page not finished, come back later! 🚧**
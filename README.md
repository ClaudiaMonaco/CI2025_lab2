# CI2025_lab2
CI - Lab 2
 
The developed algorithm integrates three main components:

1. Greedy initialization of the population: based on the Farthest Insertion heuristic, which generates high-quality initial solutions. This approach significantly reduces the “repair” effort required by the 2-opt phase.
2. Local search with 2-opt: employs the classical O(N^2) logic, ensuring stability and correctness across all tested instances.
3. Memetic component (GA + 2-opt): the Greedy-generated solutions are further optimized through genetic operators (crossover and mutation), followed by a local refinement using the 2-opt algorithm.

The algorithm proves to be robust and stable across all tested instances, although it is not yet fully optimized for speed when dealing with large problem sizes ( N = 500 /1000) .





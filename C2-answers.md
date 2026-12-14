Assignment C2: Recursive Problem Solving

Student: Okum Udeh

1. Recursive Sum

The first element is stored once at each non-empty recursive call, giving n stored elements.

The recursion uses n + 1 stack frames, including the empty-list base case.

The recursive algorithm performs n additions.

In our Python implementation, list slicing increases the actual time complexity to O(n²).

Stack space is O(n), but the copied list slices require O(n²) additional space overall.

2. Fibonacci Numbers

A generator is a Python function that uses yield to produce values and can resume execution later.

Ordinary recursive Fibonacci repeatedly calculates the same subproblems. Its running time grows exponentially, making large inputs such as 60 and 90 impractical.

Running time is the main limiting factor rather than stack memory for these inputs.

Memoization solves this problem by storing previously calculated results. It reduces the number of calculations to O(n), with O(n) auxiliary space.

3. Permutation

The number of permutations grows factorially: n!.

For example:

3 elements: 6 permutations.

4 elements: 24 permutations.

5 elements: 120 permutations.

4. Powerset

The number of possible subsets grows exponentially according to 2ⁿ.

Each additional element doubles the number of possible subsets.

5. Finding Matching Pairs

For the implemented algorithms:

Function

Best case

Average case

Worst case

find

O(n²)

O(n²)

O(n²)

find_adjacent

O(n)

O(n²)*

O(n²)

find_pairs

O(n²)

O(n²)

O(n²)

The find and find_pairs implementations use list slicing, which introduces additional copying costs.

The find_adjacent function performs n−1 pair comparisons for a non-empty list. Its total running time also depends on the number of matching pairs and the cost of constructing the result.

*The average-case estimate assumes that the number of matches grows proportionally with the input size.

6. Combinatorial Problem

The number of possible subsets grows as 2ⁿ.

A brute-force solution for 64 numbers would potentially examine 18,446,744,073,709,551,616 subsets.

Recursive backtracking with pruning reduces unnecessary exploration by stopping branches that cannot produce the target sum for positive input numbers.

The implemented solution successfully found 18 unique combinations from the 64-number dataset that add up to 469.

7. Validation Results

Recursion tests: 12 passed.

Recursion test execution time: 0.13 seconds.

Full unittest suite: 28 passed.

Full unittest execution time: 0.091 seconds.

Hard recursive challenge: 18 valid combinations.

Git branch: c2-recursion.
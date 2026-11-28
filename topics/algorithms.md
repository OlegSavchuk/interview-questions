# Algorithm Interview Questions

Algorithm problems from coding interviews. Practice explaining your approach, its complexity and the edge cases before you write code.

**108 questions.** Each has a short answer here; the full page on Prepin has two sample answers and what the interviewer is checking. Browse them all on [Algorithm Interview Questions](https://prepin.ai/questions/topic/algorithms/).

Practice them out loud with a free AI interviewer: [prepin.ai/ai-mock-interview](https://prepin.ai/ai-mock-interview/)

---

### 0/1 Knapsack Problem

To solve the 0/1 Knapsack Problem, use dynamic programming to build a table of optimal values for each sub-capacity and item. This approach has a time complexity of O(nC), where n is the number of items and C is the knapsack capacity. It efficiently finds the maximum value without exceeding the weight limit.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/knapsack-problem-maximize-value/)

<sub>Asked at: Uber · Topic: algorithms</sub>

### Add Two Large Numbers Stored as Strings

To add two large numbers stored as strings, iterate from right to left, adding digit by digit while handling carry-over, and build the result string in reverse. This simulates manual addition and works regardless of number size. The time complexity is O(n), where n is the length of the longer string.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/add-two-strings-greater-than-32-bits/)

<sub>Asked at: Waymo · Topic: algorithms</sub>

### Apply a Quadratic Function to a Sorted Array, Keep It Sorted

To apply a quadratic function to a sorted array and keep it sorted, use a two-pointer approach. Evaluate the quadratic for each element, then merge results from both ends based on the sign of the leading coefficient. This ensures O(n) time complexity and maintains sorted order efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/quadratic-formula-sorted-array/)

<sub>Asked at: LinkedIn · Topic: algorithms</sub>

### Array Differences

The difference of arrays problem asks for elements present in the first array but not in the second. A common approach is to use a filter method with includes in JavaScript, or a HashSet in Java for efficient lookups. This typically results in O(n + m) time complexity, where n and m are the lengths of the arrays.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/array-differences-algorithms/)

### Best Time to Buy and Sell Stock: Maximize Profit

Sum all positive differences between consecutive days' prices to maximize profit. This greedy approach runs in O(n) time and ensures you capture every upward price movement. You don't need to track buy or sell days explicitly, just accumulate profits whenever today's price exceeds yesterday's.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/maximize-stock-profit-n-days/)

<sub>Asked at: Apple, Dropbox · Topic: algorithms</sub>

### Buildings With an Ocean View (Array Problem)

Traverse the array from right to left, keeping track of the maximum height seen so far. Add a building's height to the result if it is taller than all buildings to its right. This approach runs in O(n) time and O(n) space. Return the result in the correct order for the final answer.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/building-heights-beach-view/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Calculate the dot product of two sparse vectors

To efficiently calculate the dot product of two sparse vectors, represent each as a hash map of index to value and iterate only through the non-zero entries. For each index present in both vectors, multiply the values and sum the results. This reduces both time and space complexity compared to iterating through all elements.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/dot-product-sparse-vectors/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Can Two Strings Be Split to Form a Palindrome?

To determine if two equal-length strings can be split and combined to form a palindrome, check if the first half of one string and the second half of the other form a palindrome, or vice versa. This can be done in linear time by comparing characters from both ends inward.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/palindrome-creation-string-split/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Capacity to Ship Packages Within D Days

Use binary search to find the minimum ship capacity between the heaviest package and the total weight. For each capacity, simulate loading packages to count days needed. The goal is to find the smallest capacity that allows all packages to be shipped within D days. This method is efficient and avoids brute force.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/vessel-transport-packages-d-days/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Check If a Number Is a Power of Two

To check if a number is a power of 2, use the bitwise operation n & (n-1) == 0 for n > 0. Iterate through the list, apply this check to each integer, and return 1 if true, 0 otherwise. This approach is efficient, running in O(1) time per element.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/power-of-two-check-algorithm/)

<sub>Asked at: Snap · Topic: algorithms</sub>

### Check If Parentheses Are Balanced in a String

Use a stack to check if parentheses are balanced by pushing for each opening parenthesis and popping for each closing one. If the stack is empty at the end and never negative during the scan, the string is balanced. This approach runs in linear time and is optimal for this problem.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/balanced-parentheses-check-algorithm/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Check If Words Are in Lexicographic Order

To determine if two words are in lexicographic order, convert both to lowercase and compare them directly. This approach handles case sensitivity and runs in O(n) time, where n is the length of the shorter word. Also, account for cases where one word is a prefix of the other.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/lexicographic-order-check/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Combine Intervals

To merge overlapping intervals, first sort the intervals by start time. Iterate through them, merging intervals that overlap by updating the end time to the maximum value. If intervals do not overlap, add them directly to the result. This approach runs in O(n log n) time due to sorting.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/combine-intervals-algorithms-meta/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Combine two sorted arrays

Use the two-pointer technique to merge two sorted arrays in linear time. Initialize pointers at the start of each array, compare elements, append the smaller one to the result, and advance the pointer. Continue until all elements are merged, ensuring O(n) time complexity. Avoid using built-in sort for efficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/combine-two-sorted-arrays/)

<sub>Asked at: Meta (Facebook), LinkedIn · Topic: algorithms</sub>

### Compute Conversion Rates Between Symbol Pairs

Use a graph-based approach where each symbol is a node and each conversion rate is a weighted edge. To find the conversion ratio between two symbols, perform a breadth-first search or depth-first search to find a path and multiply the edge weights along the path. This handles indirect conversions and missing direct rates efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/symbol-conversion-algorithm-ratios/)

<sub>Asked at: Snap · Topic: algorithms</sub>

### Count Occurrences of a Pattern in a String

To count the occurrences of a pattern in a string, iterate through the string and compare each substring of pattern length to the pattern. Increment a counter for each match, including overlaps. This brute-force approach runs in O(nm) time, where n is the string length and m is the pattern length.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/algorithm-pattern-occurrences-string/)

### Count Spaces in a String Too Large for Memory

To count spaces in a string too large for memory, read the string in manageable segments using a buffer. For each segment, iterate through its characters and increment a counter whenever a space is found. This streaming approach keeps memory usage low and ensures all spaces are counted efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/string-space-counting-algorithm/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Create a Calculator

I would implement a Calculator class with methods for add, subtract, multiply, and divide, each taking two numbers as arguments and returning the result. The divide method would check if the divisor is zero and return an error if so. This object-oriented approach keeps the code organized and easy to extend.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-a-calculator-algorithm/)

### Create a doubly linked list

To create a doubly linked list, define a node class with data, next, and prev pointers. Implement a list class with head and possibly tail pointers. Add methods to insert and remove nodes, updating both next and prev links to maintain bidirectional traversal. This structure enables efficient forward and backward navigation.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-doubly-linked-list/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Create a JavaScript Promise.all() function

To implement Promise.all, create a function that takes an array of promises and returns a new promise. Track resolved values in an array, and resolve only when all promises fulfill in order. If any promise rejects, immediately reject the returned promise. This mirrors the native Promise.all behavior.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/javascript-promise-all-function/)

<sub>Asked at: Flatiron Health, Uber · Topic: algorithms</sub>

### Create a red-black tree

To create a red-black tree, implement a binary search tree where each node is colored red or black and the tree maintains five balancing properties. Use rotations and color flips during insertion and deletion to preserve these properties, ensuring O(log n) time complexity for search, insert, and delete operations.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-red-black-tree/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Create a Simple Regex Parser

A simple regex parser can be implemented using recursion or dynamic programming. The recursive approach checks for matches character by character, handling special cases for dot and star. The dynamic programming approach builds a table to efficiently handle overlapping subproblems. Both methods require careful handling of edge cases like empty strings.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/simple-regex-parser/)

### Create a task scheduler using Python

To create a task scheduler in Python, use the time or threading modules for simple intervals, or leverage libraries like APScheduler for flexible, cron-like scheduling. APScheduler allows background execution and precise control over timing. Choose the approach based on task complexity and future scalability needs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/python-task-scheduler-algorithm/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Create an LRU cache using JavaScript

A robust way to implement an LRU cache in JavaScript is to combine a Map for fast key lookup with a doubly linked list to track usage order. This ensures both get and put operations run in O(1) time. On cache overflow, remove the least recently used node from both structures.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/lru-cache-javascript/)

### Create Parentheses

The optimal approach is to use backtracking or depth-first search to generate all valid combinations of n pairs of parentheses. At each step, add an open parenthesis if possible, and add a close parenthesis only if it would not lead to invalid syntax. This ensures all generated strings are valid.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/create-parentheses-algorithms/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Decode Message

To decode a message, determine the encryption method used, such as a Caesar cipher or character mapping. Implement the reverse algorithm using string manipulation and, if needed, ASCII values or a decryption key. Be sure to handle case sensitivity and special characters according to the problem's requirements.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/decode-message-algorithms/)

### Derived from trees

A tree is a hierarchical data structure with nodes and edges, starting from a root node. Common types include binary trees and binary search trees. Trees enable efficient searching, hierarchical data modeling, and algorithms like depth-first and breadth-first search. Clarify which aspect of trees the interviewer wants to discuss.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/derived-from-trees-algorithms/)

<sub>Asked at: Microsoft · Topic: algorithms</sub>

### Describe the function of the filter

The filter function processes an iterable, returning only those elements for which a provided function evaluates to true. It takes two parameters: a function and an iterable, and outputs a filtered iterator or list. This is useful for extracting subsets of data that meet specific criteria in a concise, efficient way.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/filter-function-algorithms-apple/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Describe the map function

The map function applies a given function to each element of an iterable, returning a new iterable with the transformed results. It is commonly used for data transformation tasks, such as converting or processing lists or arrays efficiently without explicit loops. This approach leads to concise and readable code.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/map-function-explained/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Describe the sorting function

The sorting function organizes elements in a collection into a specified order, such as ascending or descending. It can use various algorithms like Quick Sort, Merge Sort, or Bubble Sort, each with different time and space complexities. Efficient sorting is crucial for optimizing performance in many applications.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sorting-function-algorithms-interview/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Design a Data Structure With O(1) Insert, Delete, Search

Use a combination of a hash table and a dynamic array to achieve O(1) insert, delete, search, and retrieve. The hash table maps values to array indices, enabling fast lookups, while deletions are handled by swapping with the last element and updating mappings. This method trades extra space for constant time efficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/constant-time-data-structure/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Design and Implement a Password Checker

I would design a password checker that validates passwords against specific requirements using a single pass through the string. By tracking flags for each rule—such as length, uppercase, lowercase, and special character—I can efficiently verify all criteria in linear time, providing clear feedback for unmet requirements.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/password-checker-algorithm-interview/)

<sub>Asked at: Peloton · Topic: algorithms</sub>

### Desired Total

Use a hash table to store numbers as you iterate through the array, checking if the complement to reach the target sum exists. This approach solves the problem in O(n) time and O(n) space. If no valid pair is found, return None or an empty list. This efficiently finds two numbers that sum to the target.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/desired-total-algorithms-interview/)

<sub>Asked at: Meta (Facebook), Google · Topic: algorithms</sub>

### Determine how many methods exist to divide a string

To count the ways to divide a string into non-overlapping substrings, use combinatorics: for a string of length n, there are 2^(n-1) ways, since each of the n-1 positions can be a split or not. For constraints like fixed substring lengths, dynamic programming is used to count valid segmentations efficiently.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/string-division-methods-algorithms/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Determine the minimum distance between two points

The minimum distance between two points in a 2D plane is calculated using the Euclidean distance formula: sqrt((x2-x1)^2 + (y2-y1)^2). This approach is O(1) in time complexity. In code, you simply compute the difference in coordinates, square them, sum them, and take the square root.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/minimum-distance-two-points/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Determine the total ways to ascend a staircase

Use dynamic programming to solve this problem efficiently. The number of ways to reach the nth step is ways[n] = ways[n-1] + ways[n-2], assuming you can take 1 or 2 steps at a time. Initialize ways[0] and ways[1] to 1. The time and space complexity are both O(n).

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/staircase-ascend-ways-algorithms/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Determine whether two lines are parallel

To determine if two lines are parallel, calculate their slopes. If the slopes are equal, the lines are parallel; otherwise, they are not. For lines given by y = mx + b, simply compare the m values. If given two points per line, compute slope as (y2 - y1) divided by (x2 - x1) and compare the results.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/determine-parallel-lines-algorithms/)

### Diameter of a Binary Tree

Use depth-first search to compute the height of each subtree and update the diameter as the sum of left and right subtree heights at each node. The time complexity is O(n), where n is the number of nodes, since each node is visited once. This efficiently finds the longest path between any two nodes in the binary tree.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/binary-tree-diameter-length/)

<sub>Asked at: Amazon, Google · Topic: algorithms</sub>

### Discover all the permutations of a specified string

To generate all permutations of a specified string, use a recursive backtracking algorithm that swaps characters and explores all possible arrangements. This approach ensures all unique permutations are found and has a time complexity of O(n!), where n is the length of the string. Alternatively, Python's itertools.permutations can be used for a concise solution.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/string-permutations-algorithms/)

<sub>Asked at: Amazon · Topic: algorithms</sub>

### Distance Between Two Points in 3D Space

To find the distance between two points in 3D space, use the Euclidean distance formula: d equals the square root of the sum of the squared differences of their x, y, and z coordinates. This approach is efficient, with constant time complexity, and can be implemented in any programming language using basic arithmetic operations.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/distance-between-points-3d/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Distance of Edits

To solve the edit distance problem, use dynamic programming with a table to store the minimum edits for all substring pairs. At each step, consider insertion, deletion, and substitution, choosing the minimum cost. This approach runs in O(mn) time, where m and n are the lengths of the input strings.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/distance-of-edits-algorithms-google/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Duplicate a Spiral Matrix

To duplicate a spiral matrix, use a layered traversal approach, keeping track of top, bottom, left, and right boundaries, and iteratively fill the matrix in a clockwise spiral. This method ensures all elements are covered with O(N^2) time complexity for an N x N matrix. Careful boundary management prevents overwriting.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/duplicate-spiral-matrix/)

### Eliminate Duplicate Characters in a String

Use a hash set to track seen characters and build a new string by adding each character only if it has not been seen before. This approach preserves the original order and runs in linear time, O(n), making it efficient for large strings. Clarify with the interviewer about case sensitivity and order preservation.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/eliminate-duplicate-characters-string/)

### Equilibrium Tree

A balanced tree is a data structure where the heights of subtrees differ by no more than one, as in AVL trees, or are kept within certain bounds, as in Red-Black trees. Balanced trees ensure search, insert, and delete operations run in O(log n) time, unlike unbalanced trees, which can degrade to O(n) performance.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/equilibrium-tree-algorithms/)

### Evaluate a Math Expression Given as a String

A stack-based approach efficiently evaluates a math expression given as a string by handling numbers, operators, and parentheses while respecting operator precedence. This method processes the input in linear time and avoids using built-in eval functions, ensuring correctness and security.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/evaluate-mathematical-expression-string/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Fibonacci Sequence

The Fibonacci sequence can be generated efficiently using an iterative or dynamic programming approach, both with O(n) time and space complexity. These methods avoid the exponential time of naive recursion and are optimal for producing the sequence up to the nth number. Iterative solutions are straightforward and commonly used in interviews.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/fibonacci-sequence-algorithms/)

### Find a Triplet That Forms a Triangle in an Array

Sort the array and check each set of three consecutive numbers. If the sum of the two smaller numbers is greater than the largest, those three can form a triangle. This approach runs in O(n log n) time due to sorting, which is more efficient than checking all triplets with three nested loops.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/triplet-integers-triangle-algorithm/)

<sub>Asked at: LinkedIn · Topic: algorithms</sub>

### Find Alibaba in Adjacent Rooms (Coding Problem)

To locate Alibada, use either breadth-first search or depth-first search to traverse the graph of rooms, marking visited rooms to avoid cycles. This ensures you systematically check all reachable rooms. The approach is efficient, with time complexity proportional to the number of rooms and connections.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/finding-alibada-coding-challenge/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Find All Dictionary Words on a Boggle Board

Use depth-first search from each board cell, marking visited cells to prevent reuse, and organize the dictionary in a Trie for fast prefix checks. This efficiently finds all valid words by pruning impossible paths early. The method balances speed and memory, making it suitable for large boards and dictionaries.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/boggle-board-dictionary-words/)

<sub>Asked at: Microsoft · Topic: algorithms</sub>

### Find All Distinct Substrings of a String

To find all distinct substrings of a string, use a nested loop to generate every possible substring and store them in a set to ensure uniqueness. This brute-force approach has O(n^2) time complexity for a string of length n. Finally, return the set as a list of unique substrings.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/distinct-substrings-from-string/)

<sub>Asked at: Google, Robinhood · Topic: algorithms</sub>

### Find Duplicates in an Array of 1 to N in O(1) Space

The sum comparison method checks for duplicates by comparing the array's sum to n times n plus 1 divided by 2, using constant space but O(n) time. True O(1) time is not possible for this problem. This approach only works if exactly one duplicate exists and no numbers are missing.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/check-array-duplicates-constant-time/)

<sub>Asked at: Microsoft · Topic: algorithms</sub>

### Find the Smallest Missing Element in a Sorted Array

Use binary search to efficiently identify the smallest missing element in a sorted array. At each step, compare the element at mid with its expected value; if they differ, the missing element is to the left, otherwise to the right. This approach runs in O(log n) time and leverages the sorted property of the array.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/smallest-absent-element-sorted-array/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Highest Profit

To find the highest profit from a single buy and sell, use a one-pass algorithm that tracks the minimum price seen so far and the maximum profit at each step. This approach runs in linear time O(n) and constant space, ensuring efficiency. If no profit is possible, return 0.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/highest-profit-algorithms/)

### Identify a loop or cycle within a linked list

Use Floyd's Cycle-Finding Algorithm, also called the Tortoise and Hare method, to detect a loop in a linked list. This approach uses two pointers moving at different speeds and runs in O(n) time and O(1) space. If the pointers meet, a cycle exists; otherwise, the list is acyclic.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/linked-list-loop-identification/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Identify duplicate files within a file system

To identify duplicate files by content, traverse the file system and compute a hash (such as SHA256) for each file. Store hashes in a hashmap with file paths. If a hash already exists, the file is a duplicate. This approach is efficient for large file systems and avoids unnecessary file comparisons.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/identify-duplicate-files-algorithms/)

<sub>Asked at: Dropbox · Topic: algorithms</sub>

### Identify the Duplicates

To find duplicates in an array, use a hash set to track elements as you iterate. If an element is already in the set, add it to the duplicates list. This method is O(n) time and O(n) space, making it efficient for large arrays. Brute-force works for smaller inputs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/identify-duplicates-algorithms/)

### Identify the Largest Numbers

To identify the largest number in an array, iterate through the list while maintaining a variable for the current maximum. Update this variable whenever a larger number is found. This approach uses O(1) extra space and has O(N) time complexity, making it both efficient and optimal for this task.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/largest-numbers-algorithms/)

### Identify the palindromes

To identify palindromes, compare the string to its reverse or use a two-pointer approach checking characters from both ends. Both methods have O(n) time complexity. Be sure to clarify requirements regarding case sensitivity, spaces, and punctuation, as these can affect the result.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/identify-palindromes-algorithms/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Identify the shared ancestors within a tree

To find shared ancestors in a tree, use a recursive approach to locate the lowest common ancestor (LCA) of two nodes. Start at the root and traverse down, returning the node where both target nodes split into different subtrees. This method works for binary trees in O(N) time complexity.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/shared-ancestors-tree-algorithms/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Identify the Variations Between Two Strings

To identify variations between two strings, iterate through both, comparing characters at each index. Record positions where characters differ, and also note extra characters if one string is longer. This can be done in O(n) time, where n is the length of the longer string. Use arrays or lists to store differing indices.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/string-variations-algorithms/)

### Invert a Sentence

To invert a sentence, split the string into words using a language's split function, reverse the list of words, and join them back with single spaces. This approach removes extra spaces and ignores leading or trailing whitespace. The overall time complexity is O(n), where n is the sentence length.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/invert-a-sentence-algorithm/)

<sub>Asked at: Microsoft · Topic: algorithms</sub>

### Invert a string

Reverse a string by iterating from the end to the start and building a new string, or use built-in methods like slicing in Python. Both approaches have O(n) time complexity, where n is the length of the string. Consider edge cases like empty strings or single characters.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/invert-a-string-algorithm/)

<sub>Asked at: Apple, Google · Topic: algorithms</sub>

### K-Messed Array Sorting

The optimal way to sort a k-messed array is to use a min heap or priority queue of size k plus one, achieving O(n log k) time complexity. This leverages the fact that each element is at most k positions away from its correct place, making heap-based sorting efficient for this scenario.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/k-messed-array-sorting/)

### Koko is consuming bananas

Use binary search to determine the minimum eating speed at which Koko can finish all banana piles within H hours. For each speed, sum the hours needed for all piles and adjust the search range. This approach runs in O(N log M) time, where N is pile count and M is the largest pile.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/koko-banana-consumption-algorithms/)

<sub>Asked at: Amazon, Microsoft · Topic: algorithms</sub>

### Least Recently Used (LRU) Cache

An LRU Cache is implemented using a hash map and a doubly linked list to achieve O(1) get and put operations. When the cache is full, it evicts the least recently used item before adding a new one. Accessing or updating an item marks it as most recently used.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/lru-cache-algorithm-explained/)

### LeetCode 1010: Pairs of Songs Divisible by 60

To solve this, use a hash map or an array of size 60 to count remainders when each song length is divided by 60. For each song, check if there are previous songs with a complementary remainder so their sum is divisible by 60. This approach runs in O(n) time and efficiently counts valid pairs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/leetcode-song-pairs-divisible-by-60/)

<sub>Asked at: JP Morgan Chase · Topic: algorithms</sub>

### LeetCode 347: Top K Frequent Elements

To solve Top K Frequent Elements efficiently, use a hash map to count frequencies and a min-heap or bucket sort to extract the k most frequent elements. Both approaches achieve O(n log k) or O(n) time complexity, making them suitable for millions of elements. Bucket sort is optimal for linear time and space efficiency.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/top-k-frequent-elements-approach/)

<sub>Asked at: Microsoft · Topic: algorithms</sub>

### Locate the largest key in the BST that is smaller

To find the largest key in a BST that is smaller than a given number, traverse from the root, moving right when the current key is less than the target and updating the result, or left otherwise. This approach runs in O(h) time, where h is the tree height, and efficiently finds the answer without visiting all nodes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/largest-key-bst-smaller/)

### Locate the nearest value in a sorted array

Use a binary search to efficiently find the closest value to the target in a sorted array. Track the difference between the target and current elements, updating the closest value as you search. This approach has O(log n) time complexity and handles edge cases where the target is outside the array bounds.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/nearest-value-sorted-array/)

<sub>Asked at: DoorDash · Topic: algorithms</sub>

### Longest Consecutive Positive Sequence in an Array

To find the longest consecutive positive sequence in an array, iterate through the array while tracking the current positive sequence and its length. Update the maximum sequence and its indices whenever a longer positive run is found. This approach is O(n) time and O(1) space, making it efficient for large arrays.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/longest-consecutive-positive-sequence/)

<sub>Asked at: Amazon · Topic: algorithms</sub>

### Longest Path in a Directed Acyclic Graph

To find the longest path in a DAG, use depth-first search with memoization or dynamic programming after topological sorting. Both approaches efficiently compute the longest path length in O(V + E) time, where V is the number of nodes and E is the number of edges, leveraging the acyclic property of DAGs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/longest-path-directed-acyclic-graph/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Longest Subarray of Consecutive Integers

To find the longest subarray of consecutive integers, use a nested loop to check each subarray, track the min and max values, and use a set to ensure all elements are unique. If max minus min equals the subarray length minus one and all elements are unique, update the maximum length found. This approach has O(n^2) time complexity.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/longest-subarray-consecutive-integers/)

<sub>Asked at: LinkedIn · Topic: algorithms</sub>

### Longest Substring Without Repeating Characters

Use a sliding window with a hash set or map to track characters and their indices, moving the left pointer as needed to avoid repeats. This approach ensures O(n) time complexity. The maximum window length during the process gives the length of the longest substring without repeating characters.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/longest-substring-non-repeating-characters/)

<sub>Asked at: Microsoft · Topic: algorithms</sub>

### Match Buy and Sell Trades and Compute Total Profit

Use a greedy algorithm to identify all local minima as buy points and local maxima as sell points, iterating through the list once for O(n) time complexity. Pair each buy with the next sell, ensuring buys occur before sells, and sum the differences to get total profit. No trades are made if prices consistently decline.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/trades-buy-sell-pairs-profit/)

<sub>Asked at: Robinhood · Topic: algorithms</sub>

### Maximum Island Perimeter in a 2D Grid

Use depth-first or breadth-first search to traverse each island in the grid, calculating its perimeter by checking all four neighbors of each land cell. Increment the perimeter for each edge or water neighbor. Track the maximum perimeter found. This approach has O(mn) time complexity for an m by n grid.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/maximum-perimeter-island-array/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Maximum Product of Two Integers in an Array

To find the maximum product of two integers in an array, compare the product of the two largest numbers with the product of the two smallest (most negative) numbers. This can be done in O(n) time by scanning the array once to track these values. Return the greater of the two products.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/highest-product-two-integers-array/)

<sub>Asked at: Amazon · Topic: algorithms</sub>

### Merge Numbers and Their Squares in Sorted Order

Combine the list of natural numbers and their squares, then sort the merged list using an efficient algorithm like quicksort or a built-in sort, both offering O(n log n) time complexity. This method ensures optimal performance and leverages well-tested sorting routines for reliability and speed.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/efficiently-organize-natural-numbers-squares/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Minimum Parentheses to Add to Balance a String

To find the minimum parentheses to add to balance a string, scan left to right, counting unmatched opening and closing parentheses. The result is the sum of unmatched opens and unmatched closes. This approach is linear time and space efficient, as it only requires a single pass and constant extra memory.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/least-parentheses-balance-string/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Most Frequently Used Words

To find the most frequently used words, normalize the text by converting to lowercase and removing punctuation, then use a dictionary or hash map to count word occurrences. Finally, sort the unique words by their frequency. This approach runs in O(n + k log k) time, where n is text length and k is unique words.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/most-frequently-used-words/)

### Next Greater Element in an Array

Use a stack to efficiently find the Next Greater Element for each array item in O(n) time. Traverse from right to left, popping elements from the stack that are less than or equal to the current element. The top of the stack, if any, is the NGE; if the stack is empty, output -1.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/next-greater-element-array/)

<sub>Asked at: Amazon · Topic: algorithms</sub>

### Number Locator

To solve the Number Locator problem, first clarify the criteria for selecting numbers. For example, to find the number that appears an odd number of times, use a hash map to count frequencies and return the number with an odd count. This approach runs in O(n) time and uses O(n) space.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/number-locator-algorithms/)

### Number of Islands in a Grid

Use depth-first search or breadth-first search to traverse the grid, marking visited 1s as part of the same island. For each unvisited 1, increment the island count and explore all connected 1s in four directions. Time complexity is O(n squared) for an n by n grid. Only unique islands are counted.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/count-islands-nxn-grid/)

### Organize a binary array in linear time

To sort a binary array in linear time, use the counting method or the two-pointer technique. Counting zeros and ones lets you overwrite the array efficiently. Alternatively, use two pointers to swap misplaced elements in one pass. Both methods achieve O(n) time complexity and leverage the array's binary nature.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/organize-binary-array-linear-time/)

<sub>Asked at: Apple, Google · Topic: algorithms</sub>

### Prime Numbers

A prime number is a natural number greater than 1 with no divisors other than 1 and itself. To check if a number N is prime, test divisibility from 2 up to the square root of N. This approach has a time complexity of O(sqrt(N)), making it efficient for single number checks.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/prime-numbers-algorithms-interview/)

### Print All Subarrays With Sum 0

Use prefix sums and a hashmap to track sums and their indices. If a prefix sum repeats, the subarray between those indices sums to zero. This approach finds all zero-sum subarrays in O(n) time and O(n) space, making it efficient for large arrays.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/subarrays-with-sum-zero/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Product of Array Except Self

To solve the Product of Array Except Self problem efficiently, use two passes to compute prefix and suffix products for each index, achieving O(n) time and O(1) extra space (excluding the output array). This avoids division and handles zeros correctly, making it optimal for interviews.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/array-product-excluding-index/)

<sub>Asked at: Microsoft · Topic: algorithms</sub>

### Quickly identify the next largest element in an array

Use a stack to efficiently find the next greater element for each item in the array in O(n) time. Iterate through the array, and for each element, pop indices from the stack until you find a greater element or the stack is empty, updating the result array accordingly. This approach avoids nested loops and is optimal for this problem.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/next-largest-element-array/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Reverse a linked list

Reverse a singly linked list by iteratively updating each node's next pointer to point to its previous node. Use three pointers: previous, current, and next, and traverse the list in O(n) time and O(1) space. Alternatively, use recursion to reverse the pointers as you unwind the call stack.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/reverse-linked-list-algorithm/)

<sub>Asked at: Meta (Facebook), Google · Topic: algorithms</sub>

### Sales Journey

The optimal approach is to use depth-first search or breadth-first search to find the minimum root-to-leaf path sum in the sales tree. Both methods systematically explore all paths, with DFS being more space-efficient for deep trees and BFS better for wide trees. Time complexity is O(N), where N is the number of nodes.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sales-journey-algorithms/)

### Searching for the Successor in a Binary Search Tree

To find the successor in a binary search tree, check if the node has a right child; if so, the successor is the minimum in the right subtree. If not, traverse from the root, tracking the lowest ancestor greater than the node. This approach runs in O(h) time, where h is the tree height.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/successor-binary-search-tree/)

### Shift all zeros in an array to the end

Use a two-pointer approach to move all non-zero elements to the front of the array, then fill the remaining positions with zeros. This method preserves the order of non-zero elements and runs in O(n) time with O(1) space complexity. It efficiently solves the problem in-place.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/shift-zeros-to-end-array/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Shorten a collection of strings

To shorten a collection of strings, clarify the abbreviation method first, such as using the first and last character with the count of letters in between. Implement this with a loop or list comprehension for O(n) time, handling edge cases like very short strings. Ensure consistent processing for all strings in the collection.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/shorten-collection-of-strings/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Shortest Path in a Cell

To find the shortest path in a cell grid, use Breadth-First Search (BFS) since it guarantees the shortest path in an unweighted graph. Start from the top-left cell and explore all reachable neighbors, tracking visited cells to avoid cycles. The time complexity is O(mn) for an m by n grid. Return -1 if the destination is unreachable.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/shortest-path-in-a-cell/)

### Smallest Absent Integer

The optimal solution uses in-place array manipulation to mark the presence of integers from 1 to n, achieving O(n) time and O(1) space. By swapping elements to their correct positions, we can efficiently find the smallest missing positive integer without extra memory or sorting.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/smallest-absent-integer-algorithm/)

### Smallest Substring Containing All Characters

Apply the sliding window technique with two pointers and a hashtable to track required character frequencies. Expand the window to include all characters from the target string, then contract it to find the minimum valid substring. This solution runs in O(n) time, where n is the length of the main string.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/smallest-substring-containing-all-characters/)

<sub>Asked at: Dropbox · Topic: algorithms</sub>

### Sort an Array of 0s, 1s and 2s

The most efficient way to sort an array of only 0s, 1s, and 2s is the Dutch National Flag Algorithm, which sorts in a single pass with O(n) time and O(1) space. Alternatively, you can count the occurrences of each value and overwrite the array. Both approaches avoid general-purpose sorting, leveraging the limited input range.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/arrange-array-0s-1s-2s/)

<sub>Asked at: LinkedIn · Topic: algorithms</sub>

### Sort Strings With Digits Treated as Numbers

Use a custom comparator that parses strings as integers when possible, sorting numerically, and falls back to lexicographical order for non-numeric strings. This ensures strings like 2 and 10 are sorted as numbers, not by character order. The approach is efficient and handles mixed string types gracefully.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/string-sorting-algorithm-digits/)

<sub>Asked at: Bolt · Topic: algorithms</sub>

### Split an Array Into Two Equal-Sum Subarrays (Apple)

Use a linear scan to maintain a running sum while iterating through the array. If the total sum is even, split at the point where the running sum equals half the total. This approach is O(n) time and O(1) space, making it efficient for large arrays.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/divide-array-equal-sums-1/)

<sub>Asked at: Apple, Meta (Facebook) · Topic: algorithms</sub>

### Spread Information Through a Large N-ary Tree

The minimum number of iterations required to spread information through a large n-ary tree is equal to the depth of the tree. Each iteration, all informed nodes can inform one of their children in parallel, so the process completes in as many steps as the longest path from root to leaf. Time complexity is O(N).

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/n-ary-tree-information-dissemination/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Sudoku Solution Finder

A backtracking algorithm is the most effective way to solve a Sudoku puzzle. It recursively tries all possible numbers in each empty cell, backtracking when a conflict is found. This approach ensures all Sudoku rules are followed and guarantees a valid solution if one exists. Time complexity is exponential in the worst case.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/sudoku-solution-finder-algorithms/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### tic tac toe final matches

To determine Tic Tac Toe end games, check each row, column, and diagonal for three matching symbols after every move. If all cells are filled and no winner is found, declare a draw. This can be implemented with a constant time O(1) algorithm due to the fixed 3x3 board size.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/tic-tac-toe-final-matches/)

<sub>Asked at: Apple · Topic: algorithms</sub>

### Transform a matrix into a quad tree

To transform a matrix into a quad tree, use divide and conquer to recursively split the matrix into four quadrants. If all values in a quadrant are the same, create a leaf node; otherwise, keep dividing. This method efficiently compresses uniform regions and is optimal for matrices sized as powers of two.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/transform-matrix-quad-tree/)

<sub>Asked at: Uber · Topic: algorithms</sub>

### Trapping Rain Water (Elevation Map)

The optimal approach is a two-pointer technique that tracks the maximum heights from both ends, allowing a single pass through the elevation map. This method efficiently computes trapped water in O(n) time and O(1) space. Alternatively, a two-pass method using auxiliary arrays for left and right maxima achieves the same result with O(n) space.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/elevation-map-water-retention/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Two Sum: Find a Pair With a Given Sum in an Unsorted Array

Use a hash set to track seen numbers while iterating through the array. For each element, check if the complement (target minus current number) exists in the set. If found, return the pair; otherwise, add the current number to the set. This approach runs in O(n) time and uses O(n) space.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/unsorted-array-pair-sum/)

<sub>Asked at: Amazon · Topic: algorithms</sub>

### Valid Parentheses: Check Brackets in a String

Use a stack to check valid parentheses: push opening brackets, pop for closing ones, and ensure the stack is empty at the end. This algorithm runs in O(n) time and O(n) space. Alternatively, use a counter for parentheses only, reducing space to O(1), but a stack is needed for multiple bracket types.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/verify-parentheses-arrangement-string/)

<sub>Asked at: Google · Topic: algorithms</sub>

### Verify IP Address

To verify an IP address, check if the input matches IPv4 or IPv6 format. For IPv4, ensure four numeric segments between 0 and 255 separated by periods. For IPv6, check for eight groups of 1-4 hexadecimal digits separated by colons. Return IPv4, IPv6, or Neither based on the validation.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/verify-ip-address-algorithms/)

### Word Ladder: Length of the Shortest Chain

The shortest word ladder length can be found using breadth-first search, which explores all valid one-letter transformations level by level. BFS ensures the shortest path is found from the start word to the target word. The approach is efficient and commonly used for shortest path problems in unweighted graphs.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/word-ladder-concise-chain-length/)

<sub>Asked at: Meta (Facebook) · Topic: algorithms</sub>

### Word Ladder: Minimum Steps to Transform One Word to Another

Use a breadth-first search algorithm to find the shortest path from Word 1 to Word 2, where each step changes one letter and forms a valid dictionary word. This approach ensures the minimum number of operations, with time complexity proportional to the size of the dictionary and word length.

[Full sample answer and what the interviewer checks](https://prepin.ai/questions/string-transformation-minimum-operations/)

<sub>Asked at: Airbnb · Topic: algorithms</sub>

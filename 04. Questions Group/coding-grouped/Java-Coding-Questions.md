# Java coding questions, topic by topic

229 questions in 46 patterns, collected from your two LinkedIn files: 114 Easy, 98 Medium and 17 Hard. 22 are marked "Needs check".

**How to use this list**

- Work from top to bottom. Patterns go from basic to advanced inside each category, and questions go from easiest to hardest inside each pattern.
- To ask for solutions, give the pattern number, for example "solve pattern 4".

**How to read it**

- **Times** is how often the question appears in both files together. Some posts are in the files more than once, sometimes slightly reworded. "9 (7)" means 9 times in total, but only 7 if each repeated post is counted once.
- **Needs check** means the post was unclear or incomplete. The question shown is my best reading, and the reason is next to it.
- **Difficulty** is my own rating, because most posts do not give one.
- Some problems appear twice on purpose: once in plain Java and once in Java Streams. The posts ask for both, and the solutions are different.

## Summary

| No. | Category | Pattern | Questions |
|---|---|---|---|
| 1 | Data Structures & Algorithms | Numbers & Maths | 3 |
| 2 | Data Structures & Algorithms | String Basics | 8 |
| 3 | Data Structures & Algorithms | Array Basics | 7 |
| 4 | Data Structures & Algorithms | Hashing (HashMap / HashSet) | 16 |
| 5 | Data Structures & Algorithms | Two Pointers | 7 |
| 6 | Data Structures & Algorithms | Sliding Window | 5 |
| 7 | Data Structures & Algorithms | Subarray Sums (Kadane / Prefix Sum) | 2 |
| 8 | Data Structures & Algorithms | Binary Search | 2 |
| 9 | Data Structures & Algorithms | Linked List | 6 |
| 10 | Data Structures & Algorithms | Stack | 4 |
| 11 | Data Structures & Algorithms | Matrix | 3 |
| 12 | Data Structures & Algorithms | Sorting & Intervals | 3 |
| 13 | Data Structures & Algorithms | Heap / Priority Queue | 8 |
| 14 | Data Structures & Algorithms | Trees | 4 |
| 15 | Data Structures & Algorithms | Trie (Prefix Search) | 1 |
| 16 | Data Structures & Algorithms | Backtracking | 2 |
| 17 | Data Structures & Algorithms | Graphs | 4 |
| 18 | Data Structures & Algorithms | Dynamic Programming | 2 |
| 19 | Data Structures & Algorithms | Data Structure Design | 6 |
| 20 | Java Streams | Filter, Map & Limit | 14 |
| 21 | Java Streams | Flatten & Combine | 3 |
| 22 | Java Streams | Distinct & Sorting | 8 |
| 23 | Java Streams | Reduce & Statistics | 9 |
| 24 | Java Streams | Top-N & Nth Highest | 5 |
| 25 | Java Streams | Strings & Characters | 10 |
| 26 | Java Streams | Collect to Map & Partition | 5 |
| 27 | Java Streams | Grouping & Counting | 16 |
| 28 | Java Streams | Parallel Streams & Custom Collectors | 3 |
| 29 | Core Java & OOP | Language Basics | 5 |
| 30 | Core Java & OOP | Writing Correct Classes | 3 |
| 31 | Core Java & OOP | OOP Modelling | 3 |
| 32 | Core Java & OOP | Design Patterns in Code | 4 |
| 33 | Concurrency & Multithreading | Locks & Thread Coordination | 4 |
| 34 | Concurrency & Multithreading | Executors & CompletableFuture | 3 |
| 35 | Concurrency & Multithreading | Thread-Safe Data Structures | 5 |
| 36 | SQL | Selecting Rows | 3 |
| 37 | SQL | Joins | 5 |
| 38 | SQL | Grouping & Duplicates | 7 |
| 39 | SQL | Subqueries & Ranking | 6 |
| 40 | Low-Level Design (with code) | Booking & Allocation | 2 |
| 41 | Low-Level Design (with code) | Rate Limiting | 2 |
| 42 | Low-Level Design (with code) | Rules & Simulation | 1 |
| 43 | Backend Coding (Spring Boot, REST, Kafka) | REST Endpoints | 2 |
| 44 | Backend Coding (Spring Boot, REST, Kafka) | Reliability & Event Processing | 3 |
| 45 | Test Automation Code (Selenium / TestNG) | Selenium | 3 |
| 46 | Test Automation Code (Selenium / TestNG) | TestNG & Reporting | 2 |
| | **Total** | **46 patterns** | **229** |

## Data Structures & Algorithms

### 1. Numbers & Maths

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 1.1 | Check whether a number is prime. | Easy | You only need to test divisors up to the square root of the number. | 2 (1) |
| 1.2 | Take a number, reverse its digits and add the two together. Repeat until the result is a palindrome. **Needs check:** the post only says "Reverse-add palindrome problem". | Easy | Break it into two small helpers: "reverse a number" and "is it a palindrome", then loop. | 1 |
| 1.3 | Find how many zeroes are at the end of n! (n factorial) without calculating the factorial. | Medium | Each trailing zero comes from one 10, so think about which factor of 10 is the rarer one. | 1 |

### 2. String Basics

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 2.1 | Check whether a string contains only digits. | Easy | Look at each character and stop at the first one that is not a digit. | 1 |
| 2.2 | Reverse a string without using built-in reverse methods. | Easy | Swap characters from both ends and move towards the middle. | 5 (4) |
| 2.3 | Check whether a string is a palindrome (reads the same both ways). | Easy | Compare the first and last characters and move inwards. | 3 |
| 2.4 | Make the first letter of every word in a sentence a capital letter. | Easy | A letter needs changing only when the character before it is a space. | 1 |
| 2.5 | Given "FIRSTNAME#MIDDLENAME#LASTNAME@AGE": count the "#" characters, replace "#" with "$", make the first name uppercase, make the last name lowercase, and reverse the first name. | Easy | Find the positions of "#" and "@" first; every other step uses those positions. | 1 |
| 2.6 | Reverse the order of the words in a sentence, but keep the letters inside each word as they are. | Easy | Treat each word as one unit and read the units from the end. | 5 (3) |
| 2.7 | Find the longest common prefix of a list of strings. | Easy | Start with the first word as your guess and shorten it whenever another word disagrees. | 3 (2) |
| 2.8 | Check whether one string is a rotation of another (example: "ajith" and "thaji"). **Needs check:** the post only says "String Rotation (ajith - thaji)"; it could also mean "rotate a string by k". | Easy | Think about what you see if you write the first string twice in a row. | 2 (1) |

### 3. Array Basics

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 3.1 | Find the highest number in a list. | Easy | Keep the best value seen so far while you loop once. | 2 (1) |
| 3.2 | Find the minimum and the maximum of an array in one loop. | Easy | Track two values at the same time instead of looping twice. | 1 |
| 3.3 | Find the second largest number in an array or list. | Easy | Keep the top two values as you go, and be careful with duplicates of the largest. | 4 (3) |
| 3.4 | Find the missing number in an array of consecutive numbers (1 to n). | Easy | You know what the total should be; compare it with what you have. | 4 (3) |
| 3.5 | Best time to buy and sell a stock: find the biggest profit from one buy and one later sell. | Easy | As you walk through the days, remember the cheapest price so far. | 2 |
| 3.6 | Sort an array without using the built-in sort(). | Easy | Start with a simple method that keeps swapping neighbours that are in the wrong order. | 1 |
| 3.7 | Rotate an ArrayList of integers to the right by k positions and print it (example: [1,2,3,4,5], k=2 gives [4,5,1,2,3]). | Medium | k can be larger than the list, and reversing parts of the list can do the move in place. | 1 |

### 4. Hashing (HashMap / HashSet)

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 4.1 | Count how many times each number appears in an array. | Easy | Use the number as the key and its count as the value. | 1 |
| 4.2 | Count how many times each character appears in a string. (One post says: without using a HashMap.) | Easy | Same as counting numbers; without a map, a small array indexed by character works. | 7 (5) |
| 4.3 | Find the duplicate elements in an array or list (numbers or strings). | Easy | A HashSet tells you straight away when you have already seen a value. | 9 (7) |
| 4.4 | Remove duplicates from a list. (One post says: keep the original order.) | Easy | Pick a Set that remembers insertion order. | 3 (2) |
| 4.5 | Remove duplicate characters from a string. | Easy | Add a character to the result only the first time you meet it. | 3 (2) |
| 4.6 | Find the intersection of two arrays (the values that are in both). | Easy | Put one array in a Set and check the other against it. | 1 |
| 4.7 | Check whether two strings are anagrams (same letters, different order). | Easy | Two anagrams have exactly the same character counts. | 4 (3) |
| 4.8 | Find the first repeating character in a string. | Easy | The first character that is already in your Set is the answer. | 4 (3) |
| 4.9 | Find the first non-repeating character in a string. (One post asks the same for a list of 1 million integers.) | Easy | Go through the data twice: once to count, once to find the first count of 1. | 10 (8) |
| 4.10 | Find the second non-repeating character in a string. | Easy | Reuse the previous solution, but do not stop at the first match. | 2 (1) |
| 4.11 | Find the last non-repeating character in a string. | Easy | Same counts as before; think about which end you start the second pass from. | 1 |
| 4.12 | Given an order history, find the most recent order for each user. | Easy | Keep one "best so far" order per user ID. | 1 |
| 4.13 | Loop through an array and answer a lookup question about its values. **Needs check:** the post only says "Array traversal and lookup-based problem"; the exact problem is not given. | Easy | Store what you have seen in a map or set so each lookup is fast. | 1 |
| 4.14 | Two Sum: find the first two numbers in an array that add up to a target. **Needs check:** one of the posts words it as "find the first two pair sum in a given array". | Easy | For each number, ask whether the number you still need has already been seen. | 2 |
| 4.15 | Find all pairs in an array that add up to a target. (One post adds: once a number is used in a pair, it cannot be used again.) | Medium | Same idea as Two Sum, but count the leftovers so that each number is used the right number of times. | 6 (5) |
| 4.16 | Given a list of city names, return the city with the highest number of repeated characters. **Needs check:** the post shows the input but not the expected output, so how to count "repeated" is unclear. | Medium | Write a helper that gives one city a score, then keep the city with the best score. | 1 |

### 5. Two Pointers

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 5.1 | Move all zeroes to the end of an array and keep the order of the other numbers. | Easy | One pointer reads, the other marks where the next non-zero number goes. | 6 (4) |
| 5.2 | Move all even numbers to the left side of an array and all odd numbers to the right. | Easy | Start from both ends and swap when both sides are wrong. | 1 |
| 5.3 | Merge two sorted arrays into one sorted array. | Easy | Compare the front items of both arrays and take the smaller one. | 2 (1) |
| 5.4 | Merge two sorted arrays in O(m+n) without using extra space. | Medium | Fill from the back, where the free space is. | 2 |
| 5.5 | Rearrange an array so positive and negative numbers alternate and each group keeps its order (input [2,5,7,-1,3,-6,-8,4,7]). **Needs check:** the expected output in the post has one number fewer than the input (the 3 is missing), so it is probably a typo. | Medium | Keep one pointer for the next positive and one for the next negative. | 1 |
| 5.6 | 3Sum: find all unique triplets in an array that add up to a target. | Medium | Sort first, fix one number, and the rest becomes a two-pointer pair search. | 5 (4) |
| 5.7 | Trapping Rain Water: given bar heights, find how much water stays between the bars. | Hard | The water above a bar depends on the tallest bar on each side of it. | 1 |

### 6. Sliding Window

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 6.1 | Numbers arrive one by one. Find the window of k numbers with the largest sum. **Needs check:** the post does not say whether the window size is fixed; a fixed size k is assumed. | Easy | When the window moves, add the new number and remove the old one instead of adding everything again. | 1 |
| 6.2 | Find the longest substring without repeating characters. | Medium | Grow the window to the right and shrink it from the left when a character repeats. | 11 (10) |
| 6.3 | Find the longest substring that has at most K different characters. (Follow-ups: make it O(n); what changes if K = 2?) | Medium | Keep a count of each character in the window and shrink when there are too many different ones. | 2 (1) |
| 6.4 | Keep a live count of orders in the last minute (a rolling window over time). **Needs check:** the post says "dynamic window aggregation (rolling order count per minute)" without exact input or output. | Medium | Old events must leave the window as time moves, so keep them in time order. | 1 |
| 6.5 | Given a stream of request response times, find the longest period where every request stayed under X ms. Events can arrive out of order. | Hard | Solve it for ordered events first, then think about how long to hold events back to put them in order. | 1 |

### 7. Subarray Sums (Kadane / Prefix Sum)

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 7.1 | Find the largest sum of any continuous subarray. | Medium | At each number, decide whether to continue the current run or start a new one. | 1 |
| 7.2 | Find the longest subarray whose sum is exactly K. | Medium | Remember each running total and the first place where you saw it. | 1 |

### 8. Binary Search

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 8.1 | Find the first and last position of a target in a sorted array in O(log n). Return [-1,-1] if it is not there. | Medium | Finding the target once is not enough; keep searching on one side. | 1 |
| 8.2 | Search for a target in a rotated sorted array in O(log n). (One post only says "Rotated & sorted array".) | Medium | At least one half around the middle is always sorted. | 4 |

### 9. Linked List

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 9.1 | Reverse a linked list. | Easy | Before you change a link, save the node that comes next. | 1 |
| 9.2 | Merge two sorted linked lists. | Easy | A dummy first node makes the edge cases disappear. | 1 |
| 9.3 | Detect whether a linked list has a cycle. | Easy | Move two pointers at different speeds and see if they meet. | 1 |
| 9.4 | Detect a cycle in a linked list and return the node where the cycle starts. | Medium | After the two pointers meet, the distance from the head has a useful pattern. | 1 |
| 9.5 | Separate the odd and even integers of a linked list. **Needs check:** the post says "separate/find odd and even integers"; it could mean by value or by position. | Medium | Build two separate chains and join them at the end. | 1 |
| 9.6 | Reverse a linked list in pairs (1→2→3→4→5 becomes 2→1→4→3→5). | Medium | Work on two nodes at a time and keep a link to the part before them. | 2 (1) |

### 10. Stack

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 10.1 | Check whether the brackets in a string are balanced. | Easy | The last bracket opened must be the first one closed. | 2 (1) |
| 10.2 | Design a stack where push, pop and getMin all take O(1) time. | Medium | Each entry can remember what the minimum was when it was added. | 1 |
| 10.3 | Build an iterator that flattens a nested list of integers. | Medium | Open up an inner list only when you reach it. | 1 |
| 10.4 | Check whether a string of {, } and \* can be made balanced, where \* is a wildcard. | Medium | Instead of one count of open brackets, track the lowest and highest possible count. | 2 (1) |

### 11. Matrix

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 11.1 | Given a matrix, a position and a value k, return the sum of that cell and all its neighbours within distance k, including diagonals. | Medium | The cells form a square; take care that it does not go past the edges. | 1 |
| 11.2 | Rotate an N x N matrix by 90 degrees in place. | Medium | Two simple flips give the same result as one rotation. | 1 |
| 11.3 | Print a matrix in spiral order. | Medium | Keep four borders and move one of them inwards after each side. | 1 |

### 12. Sorting & Intervals

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 12.1 | Merge overlapping intervals (for example, meeting times). | Medium | Sort by start time, then compare each interval only with the last merged one. | 3 |
| 12.2 | Given overlapping promotion time windows, find the total time covered by discounts. | Medium | Overlapping time must be counted once, so merge first. | 1 |
| 12.3 | Given login and logout times of players, find the highest number of players active at the same time. | Medium | Treat each login as +1 and each logout as -1 and go through them in time order. | 1 |

### 13. Heap / Priority Queue

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 13.1 | Find the kth largest element in an unsorted array. | Medium | You only need to keep k elements, not sort everything. | 2 |
| 13.2 | Find the kth largest element in a stream of numbers. | Medium | Keep the same small heap alive between calls. | 1 |
| 13.3 | Return the k most frequent words, sorted by frequency and then alphabetically. | Medium | Count first; the hard part is the comparison rule for ties. | 2 (1) |
| 13.4 | Keep the top K most frequent items while events keep arriving. | Medium | Counts change all the time, so think about how to update an item's place cheaply. | 3 |
| 13.5 | Design a live leaderboard that always gives the top K players. | Medium | You need fast score updates and sorted order at the same time, so combine two structures. | 1 |
| 13.6 | Task Scheduler: order tasks by priority (or with a waiting time between equal tasks) so the work finishes as early as possible. **Needs check:** the post says "Task Scheduler / Priority-Based Scheduling", which can mean either version. | Medium | Always pick the most urgent or most frequent task that is allowed to run. | 1 |
| 13.7 | Merge K sorted lists into one sorted list. (One post describes it as merging many live player-stat streams in global order.) | Hard | At any moment, only the front item of each list can be next. | 2 |
| 13.8 | Find the median of a stream of numbers at any time. | Hard | Split the numbers into a smaller half and a larger half. | 1 |

### 14. Trees

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 14.1 | Print a binary tree level by level (level-order traversal). | Medium | A queue gives you the nodes in the right order. | 1 |
| 14.2 | Find the lowest common ancestor of two nodes in a binary tree. | Medium | Ask each subtree whether it contains one of the nodes. | 1 |
| 14.3 | Check whether a binary tree has a duplicate subtree. | Medium | Turn each subtree into a text key so you can compare them. | 1 |
| 14.4 | Turn a binary tree into a string and rebuild the same tree from it (serialize and deserialize). | Hard | The string must also record where children are missing. | 1 |

### 15. Trie (Prefix Search)

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 15.1 | Build an autocomplete search that suggests words for a typed prefix. | Medium | Words with the same prefix can share the same path in a tree of letters. | 2 |

### 16. Backtracking

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 16.1 | Print all permutations of a string. (One post only says "Permutation-based coding problem".) | Medium | Choose a character, solve the rest, then undo the choice. | 2 |
| 16.2 | Combination Sum II: find all unique combinations that add up to a target, using each number once. | Medium | Sort first so you can skip equal numbers at the same step. | 1 |

### 17. Graphs

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 17.1 | Detect a cycle in a directed graph. (One post asks it for service dependencies and also wants invalid references found.) | Medium | A node you reach again while it is still "in progress" means a cycle. | 2 |
| 17.2 | Find duplicate or fake user accounts by linking accounts that share details. **Needs check:** the post only says "Detect fraud or duplicate user accounts across contests". | Medium | Accounts that share one detail belong to the same group, and groups can join up. | 1 |
| 17.3 | Dijkstra's algorithm: find the shortest path from one node to the others in a weighted graph. | Medium | Always continue from the closest node you have not finished yet. | 1 |
| 17.4 | Word Ladder: change one word into another, one letter at a time, using the fewest steps. | Hard | Each word is a node, and "one letter different" is a link. | 1 |

### 18. Dynamic Programming

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 18.1 | Coin Change: find the fewest coins needed to make an amount. | Medium | The answer for an amount depends on answers for smaller amounts. | 1 |
| 18.2 | Find the length of the longest increasing subsequence. | Medium | For each number, look at which earlier sequences it can extend. | 1 |

### 19. Data Structure Design

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 19.1 | Design a structure with insert, delete, search and getRandom, all in O(1). | Medium | A map is fast to search and an array is fast to pick from at random, so combine them. | 1 |
| 19.2 | Design a time-based key-value store: save values with a timestamp and read the value as it was at a given time. | Medium | The timestamps for each key are already in sorted order. | 1 |
| 19.3 | Design a transit system with entry(rider, station), exit(rider, station) and getAverageTransitTime(from, to). | Medium | Keep open trips separate from finished totals. | 1 |
| 19.4 | Design a phonebook that changes over time and supports lookup by name, by number and by prefix. | Medium | One structure cannot do every lookup fast, so keep several in step. | 1 |
| 19.5 | Implement an LRU cache with O(1) get and put. | Medium | You need fast lookup and a "recently used" order at the same time. | 8 (7) |
| 19.6 | Implement an LFU cache (remove the least frequently used item) with O(1) operations. **Needs check:** one post says "least-used items", which could also mean LRU. | Hard | Group the keys by how often they were used and track the lowest group. | 2 |

## Java Streams

### 20. Filter, Map & Limit

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 20.1 | Filter the even numbers from a list. | Easy | One filter with a remainder check. | 1 |
| 20.2 | Find the first 3 odd numbers in a list. | Easy | Filter first, then stop early. | 2 (1) |
| 20.3 | Take the odd numbers from a list and square them. | Easy | First choose the items, then change them. | 1 |
| 20.4 | Keep only the even numbers, multiply each by a constant (for example 5), then print them. (One post asks for the sum instead.) | Easy | Same as before; only the last step changes. | 2 |
| 20.5 | Get the 2nd and 3rd elements of a list. | Easy | Jump over some items, then take a few. | 1 |
| 20.6 | Find the numbers that start with 1. | Easy | It is easier to check the first digit as text. | 1 |
| 20.7 | From a list of car names, capitalise every name longer than 3 letters. | Easy | One condition and one change per name. | 1 |
| 20.8 | Filter the palindrome words from a list. | Easy | Write the palindrome check as a small method and pass it to the filter. | 1 |
| 20.9 | Join all employee names into one comma-separated string. | Easy | There is a ready-made collector for joining text. | 1 |
| 20.10 | Find the first employee whose salary is above 50,000. | Easy | The result may not exist, so expect an Optional. | 1 |
| 20.11 | Find the employees whose salary is above a given value. | Easy | Filter on a field instead of on the item itself. | 3 (2) |
| 20.12 | Find the employees who joined after a given year. | Easy | Take the year out of the joining date and compare it. | 2 (1) |
| 20.13 | Find the common elements of two lists. | Easy | Stream one list and ask whether the other one contains each item. | 2 |
| 20.14 | Find the missing number(s) in a list of consecutive numbers. | Easy | Generate the full range and keep what the list does not have. | 1 |

### 21. Flatten & Combine

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 21.1 | Flatten a list of lists into one list with flatMap(). (One post also asks you to remove duplicates.) | Easy | Each inner list becomes its own small stream. | 4 (3) |
| 21.2 | Combine two lists into one and keep only the unique values. (One post asks only for the combined list.) | Easy | Join the two streams first, then remove repeats. | 3 |
| 21.3 | Flatten nested employee and project lists into one list of projects. | Medium | Go from each employee to their list, then open that list up. | 1 |

### 22. Distinct & Sorting

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 22.1 | Remove duplicates from a list using streams. | Easy | One built-in step does it. | 7 (5) |
| 22.2 | Sort numbers in ascending and descending order. | Easy | Natural order is the default; reverse order needs a comparator. | 2 |
| 22.3 | Remove duplicates from a list and sort it in descending order. | Easy | Join the two steps above and think about which should come first. | 1 |
| 22.4 | Merge two integer arrays into one sorted array. | Easy | Turn both arrays into one stream before sorting. | 1 |
| 22.5 | Sort employees by one field, such as salary (or name), using Comparator and streams. | Easy | Tell the comparator which field to look at. | 7 (4) |
| 22.6 | Sort employees by more than one field, for example salary and then name. | Easy | The second comparison is used only when the first is a tie. | 4 |
| 22.7 | Filter employees by experience and salary, then print them in ascending or descending order. | Easy | Join two conditions, then sort. | 1 |
| 22.8 | Remove duplicates from a list of custom objects based on one field. | Medium | distinct() compares whole objects, so you need another way to remember the keys you have seen. | 1 |

### 23. Reduce & Statistics

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 23.1 | Find the sum of a list with reduce(). | Easy | Start from zero and combine two values at a time. | 1 |
| 23.2 | Find the maximum and minimum number in a list. | Easy | An empty list has no maximum, so the result is an Optional. | 4 (3) |
| 23.3 | Count how many numbers are even and how many are odd. | Easy | Split into two groups and count each one. | 1 |
| 23.4 | Find the longest string in a list (or the longest word in a sentence). | Easy | It is a "max" problem where you compare by length. | 2 |
| 23.5 | Find the total salary of all employees as efficiently as possible. | Easy | Use a stream made for primitive numbers to avoid boxing. | 1 |
| 23.6 | Find the average salary of all employees. | Easy | Turn each employee into a number first. | 2 (1) |
| 23.7 | Find the sum, average, minimum and maximum (and count) of a list of numbers or salaries in one go. | Easy | One statistics object can hold all five results. | 3 |
| 23.8 | Find the employee with the highest salary. | Easy | Compare employees by salary and keep the whole object. | 3 (2) |
| 23.9 | Find the youngest and the oldest employee. | Easy | Same idea, using age or date of birth. | 1 |

### 24. Top-N & Nth Highest

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 24.1 | Find the second highest number in a list. | Easy | Remove duplicates before you sort and skip. | 7 (5) |
| 24.2 | Find the second-highest salary (or the employee who earns it). | Easy | Same steps as above, but on a field. | 5 (4) |
| 24.3 | Find the second-highest salary in the IT department. | Easy | Narrow down to one department first. | 1 |
| 24.4 | Find the top N highest-paid employees or salaries. | Easy | Sort from high to low, then cut the stream. | 3 (2) |
| 24.5 | Find the 3rd-highest (or Nth-highest) salary. | Medium | Turn the fixed "skip 1" into something based on N. | 3 (2) |

### 25. Strings & Characters

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 25.1 | Reverse a string using streams. | Easy | Turn the string into characters and rebuild it back to front. | 1 |
| 25.2 | Sort the characters of a string. | Easy | Characters sort like numbers. | 1 |
| 25.3 | Remove duplicate characters from a string using streams. | Easy | The same step that removes duplicates from a list works on characters. | 1 |
| 25.4 | Reverse each word in a sentence but keep the word order. | Easy | Split, change each word, join again. | 1 |
| 25.5 | Count the vowels and consonants in a string. | Easy | Ignore anything that is not a letter, then split into two groups. | 1 |
| 25.6 | Check whether two strings are anagrams using streams. | Easy | Bring both strings to the same standard form and compare. | 1 |
| 25.7 | Count how many times each character appears in a string using streams. | Easy | Group equal characters together and count each group. | 7 (6) |
| 25.8 | Find the first repeated character in a string using streams. | Medium | The order of the characters matters, so choose a map that keeps it. | 2 |
| 25.9 | Find the first non-repeated character in a string using streams. | Medium | Count in the original order, then take the first count of 1. | 7 (6) |
| 25.10 | Find the second non-repeated character in a string using streams. | Medium | Same as above with one more step before you take the first. | 2 (1) |

### 26. Collect to Map & Partition

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 26.1 | Split a list of numbers into even and odd. | Easy | There is a collector made for yes/no groups. | 2 |
| 26.2 | Split employees into those who earn more than 50,000 and the rest. | Easy | Same collector with a condition on a field. | 1 |
| 26.3 | Convert a list into a map (for example, employee ID → employee). | Easy | You need one function for the key and one for the value. | 6 (5) |
| 26.4 | Convert a list into a map when some keys are repeated. | Medium | Tell the collector what to do when two items want the same key. | 1 |
| 26.5 | Sort a map by its values (or by its keys). | Medium | Stream the entries, and collect into a map that keeps order. | 6 (5) |

### 27. Grouping & Counting

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 27.1 | Group employees by department. | Easy | You only need to say what the group key is. | 11 (8) |
| 27.2 | Count the employees in each department. | Easy | Group as before, but keep a number instead of a list. | 3 (2) |
| 27.3 | Count how many times each word appears in a list or a sentence. | Easy | The word itself is the group key. | 2 |
| 27.4 | Group names by their first letter and count them. | Easy | The key can be worked out from the item. | 1 |
| 27.5 | Find the duplicate elements in a list using streams. (Follow-ups in the posts: keep the original order; also get the first duplicate.) | Medium | Count each item and keep those with more than one. | 11 (9) |
| 27.6 | Find the average salary in each department. | Medium | A second collector can work inside each group. | 3 |
| 27.7 | Find the total amount per group (transactions per category, or revenue per customer). | Medium | Same shape as the average, with a sum inside each group. | 2 |
| 27.8 | Find the highest-paid employee in each department. | Medium | Look for the maximum inside each group. | 5 |
| 27.9 | Find both the highest-paid and the lowest-paid employee in each department. | Medium | You need two results from each group. | 1 |
| 27.10 | Find the employees who have the same salary. | Medium | Group by salary and ignore groups of one. | 1 |
| 27.11 | Group employees by two keys, for example department and then designation or gender. (One post also wants a count.) | Medium | A group can contain another grouping. | 3 |
| 27.12 | Find the 3 elements that appear most often in a list. | Medium | Count first, then sort the counts. | 1 |
| 27.13 | Find the department with the most employees. | Medium | Count per department, then find the largest entry. | 2 |
| 27.14 | Find the department with the highest average salary. | Medium | Average per department, then find the largest entry. | 1 |
| 27.15 | Find the second-highest-paid employee in each department. | Hard | Each group needs its own sort-and-skip after grouping. | 2 |
| 27.16 | Find the employees who earn more than the average of their own department. | Hard | You need the averages ready before you can filter. | 1 |

### 28. Parallel Streams & Custom Collectors

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 28.1 | Print all employee names using a parallel stream. | Easy | Notice what happens to the order. | 1 |
| 28.2 | Find the bug in code that uses parallel streams. **Needs check:** the post does not include the code. | Medium | Look for data that several threads change at the same time. | 1 |
| 28.3 | Write your own custom Collector. | Hard | A collector has separate parts: create, add, combine and finish. | 1 |

## Core Java & OOP

### 29. Language Basics

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 29.1 | Loop through a HashMap and read its keys and values. | Easy | Going through entries avoids a second lookup. | 1 |
| 29.2 | Convert a String to a LocalDate. | Easy | The text format must match a date pattern. | 1 |
| 29.3 | Use Optional to avoid a NullPointerException. | Easy | Say what should happen when the value is missing. | 1 |
| 29.4 | Create and throw a custom exception. | Easy | First decide whether callers must be forced to handle it. | 1 |
| 29.5 | Write code to serialize an object to a file and read it back. | Medium | The class must allow it, and some fields may need to be left out. | 1 |

### 30. Writing Correct Classes

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 30.1 | Write equals() and hashCode() correctly for a class. | Easy | Both methods must use the same fields. | 2 |
| 30.2 | Sort custom objects using Comparable and Comparator, with example code. | Easy | One lives inside the class, the other outside it. | 4 (3) |
| 30.3 | Write an immutable class. | Medium | Think about fields that can still be changed from outside, such as lists and dates. | 10 (9) |

### 31. OOP Modelling

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 31.1 | Calculate the area of different shapes using OOP. | Easy | Every shape has an area, but each one calculates it differently. | 1 |
| 31.2 | B and C are children of A, and D is a child of C. Write this hierarchy with Java 17 sealed classes. | Easy | Each child must also say whether it is open or closed for more children. | 1 |
| 31.3 | Model a savings bank account using OOP concepts. | Medium | Decide which data must be protected and which rules belong to the account. | 1 |

### 32. Design Patterns in Code

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 32.1 | Write a Singleton class and make it thread-safe. (One post asks for all versions.) | Medium | Ask what happens if two threads ask for the object at the same moment. | 10 (8) |
| 32.2 | Implement the Factory pattern without a long if-else chain. | Medium | Let each type register itself under a key. | 2 |
| 32.3 | Implement the Strategy pattern. **Needs check:** the post only gives the pattern name. | Medium | Put each version of the behaviour behind the same interface. | 1 |
| 32.4 | Implement the Builder pattern. **Needs check:** the post only gives the pattern name. | Medium | Collect the values step by step and create the object only at the end. | 1 |

## Concurrency & Multithreading

### 33. Locks & Thread Coordination

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 33.1 | Write a program to show whether two threads can run two synchronized methods at the same time, and explain why. **Needs check:** the post describes the topic but not the exact code. | Medium | Ask which object each method locks. | 1 |
| 33.2 | Write a program that creates a deadlock. | Medium | Two threads, two locks, opposite order. | 2 (1) |
| 33.3 | Print odd and even numbers in order using two threads. | Medium | Each thread must wait for its turn and then wake the other. | 2 |
| 33.4 | Solve the Producer–Consumer problem. | Medium | Producers wait when the buffer is full, and consumers wait when it is empty. | 5 (4) |

### 34. Executors & CompletableFuture

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 34.1 | Process 100 records with a pool of 8 threads and return the response only after all records are done. | Medium | Submit everything first, then wait once for the whole group. | 1 |
| 34.2 | Use CompletableFuture to call several services in parallel and combine the results. **Needs check:** two of the three mentions only say "CompletableFuture real-time scenario". | Medium | Start all the calls before you wait for any of them. | 3 (2) |
| 34.3 | Add a time limit to CompletableFuture calls (example: 5 downstream calls must finish within 2 seconds). | Medium | Decide what to return for a call that is late. | 2 |

### 35. Thread-Safe Data Structures

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 35.1 | Show a case where HashMap fails with several threads and ConcurrentHashMap works. **Needs check:** the post only says "ConcurrentHashMap vs HashMap scenario". | Easy | Let many threads update the same keys and compare the final counts. | 2 (1) |
| 35.2 | Implement a blocking queue. **Needs check:** the post only says "BlockingQueue implementation". | Medium | It is Producer–Consumer hidden inside one class. | 1 |
| 35.3 | Implement a thread-safe in-memory cache without third-party libraries. | Medium | Checking for a key and adding it must be one single step. | 4 |
| 35.4 | Build a fast in-memory queue with many producers, many consumers and task priorities. | Hard | Start from a blocking queue and change how the next item is chosen. | 1 |
| 35.5 | Implement a thread-safe LRU cache. (One post asks for a lock-free version.) | Hard | Even a read changes the "recently used" order, so reads also need care. | 3 |

## SQL

### 36. Selecting Rows

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 36.1 | Read one page of rows, for example first and last name for 20 users starting from the 5th row. | Easy | Decide how many rows to skip and how many to take, and always sort first. | 5 (2) |
| 36.2 | Turn codes into names (A → Apple, B → Banana) and handle NULL values in a query. | Easy | SQL has its own if/else, and a function that picks the first non-null value. | 2 |
| 36.3 | List all tables in a database and their columns. | Easy | The database keeps information about itself in system tables. | 1 |

### 37. Joins

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 37.1 | Write an INNER JOIN between two tables of your choice. (One post only says "basic join-based queries".) | Easy | Find the column that links the two tables. | 4 (2) |
| 37.2 | Show all employees with their department. Follow-up: also include employees who have no department. | Easy | The join type decides whether unmatched rows stay. | 1 |
| 37.3 | Get employee details for a given project name, using Employee and Project tables. | Easy | Join first, then filter by the project name. | 1 |
| 37.4 | Find records in one table that have no matching record in another table. | Easy | Keep every row from the left side and look for the empty matches. | 1 |
| 37.5 | Find employees who earn more than their manager, from one Employee table with a manager_id. | Medium | Use the same table twice with two different names. | 1 |

### 38. Grouping & Duplicates

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 38.1 | Group employees by department and count them. | Easy | One result row per department. | 4 (2) |
| 38.2 | Find the highest salary in each department. | Easy | Same grouping with a different function. | 2 (1) |
| 38.3 | From 100K insurance policies, find the total premium for each state. | Easy | Same grouping, adding up an amount. | 1 |
| 38.4 | Write a query that uses GROUP BY with HAVING. **Needs check:** the post does not give a specific table or condition. | Easy | HAVING filters groups, not single rows. | 1 |
| 38.5 | Find duplicate rows in a table (one post: customers with the same email more than once). | Easy | Group by the columns that should be unique and look at the group size. | 6 (4) |
| 38.6 | Find employees who have the same salary. | Medium | Find the repeated salaries first, then go back for the employees. | 2 (1) |
| 38.7 | Remove duplicate records from a table but keep one copy. | Medium | Give the copies numbers so you know which one stays. | 3 (2) |

### 39. Subqueries & Ranking

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 39.1 | Find the second-highest salary. (Four posts say: without LIMIT or TOP.) | Medium | It is the highest salary below the highest one. | 14 (10) |
| 39.2 | Find the Nth-highest salary. | Medium | Decide first how ties should be counted. | 2 (1) |
| 39.3 | Rank rows with RANK(), for example players on a leaderboard by score. **Needs check:** one post only says "application of the RANK() function"; the other asks for an efficient leaderboard query. | Medium | A window function adds a rank without merging rows. | 2 |
| 39.4 | Find employees who earn more than the average salary of their department. | Medium | Each row must be compared with a value from its own group. | 2 (1) |
| 39.5 | Find the second-highest salary in each department. | Hard | Restart the ranking for every department. | 1 |
| 39.6 | Write a query for user retention after 1, 7 and 30 days (D1/D7/D30) without counting a user twice. | Hard | Fix each user's first day, then check for activity on exact later days. | 2 (1) |

## Low-Level Design (with code)

### 40. Booking & Allocation

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 40.1 | Design a parking lot: how users know a slot is empty, how the first user gets a slot, and how the next free slot is found after someone leaves. | Medium | Think about which structure always gives you the best free slot quickly. | 1 |
| 40.2 | Design a reservation system: search availability, hold a seat, confirm a booking and prevent double booking. | Medium | A held seat is a third state between free and booked, and it must expire. | 1 |

### 41. Rate Limiting

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 41.1 | Implement a rate limiter, for example 5 requests per user per minute. (One post also wants fairness between users and short bursts allowed.) | Medium | Decide what you must remember for each user to allow or reject the next request. | 13 (10) |
| 41.2 | Implement rate limiting (token bucket or leaky bucket) that works across many service instances. | Hard | The count must live in one shared place and be updated in one step. | 1 |

### 42. Rules & Simulation

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 42.1 | Machine coding: build a cricket scoreboard. Read ball-by-ball input (runs, wides, no-balls, wickets), print player and team scores after each over, change strike and decide the winner. | Hard | Let each ball update small objects such as player, over and team instead of one big method. | 1 |

## Backend Coding (Spring Boot, REST, Kafka)

### 43. REST Endpoints

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 43.1 | Write a complete Spring Boot REST controller for `/employee/details/123?city=kolkata`. | Easy | One value is part of the path and the other is a query parameter. | 1 |
| 43.2 | Implement pagination (and sorting) in a Spring Boot API. | Easy | Spring Data can build the page for you if you pass the right object. | 3 (2) |

### 44. Reliability & Event Processing

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 44.1 | Retry failed REST API calls, with a growing wait between tries. | Medium | Decide which errors are worth retrying and when to stop. | 3 (2) |
| 44.2 | Handle duplicate Kafka messages so that each event is processed only once. | Medium | Give every event an ID and check whether you have already handled it. | 3 (2) |
| 44.3 | Process event streams in batches and write the combined results to a database. **Needs check:** the post gives one line without input or output. | Hard | Collect in memory, write in groups, and plan for a failure in the middle. | 1 |

## Test Automation Code (Selenium / TestNG)

### 45. Selenium

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 45.1 | Write Selenium code to handle multiple browser windows. | Easy | Save the first window's ID before you switch. | 1 |
| 45.2 | Write the syntax of a fluent wait and give one case where you would use it. | Easy | You set the time limit, how often to check, and what to ignore. | 1 |
| 45.3 | Write Selenium code to handle an authentication pop-up. | Medium | This pop-up belongs to the browser, not the page. | 1 |

### 46. TestNG & Reporting

| # | Question | Difficulty | Key idea (hint) | Times |
|---|---|---|---|---|
| 46.1 | Write the method of TestNG's IAnnotationTransformer interface. | Medium | It lets you change test annotations while the tests run. | 1 |
| 46.2 | Write code for custom test reports (Extent Report and Allure). | Medium | Hook into the test start, pass and fail events. | 1 |

## Borderline questions I left out

These are close to coding questions, but the posts ask for a discussion, a high-level design or a prediction, or they give no actual question. Line numbers are there so you can look them up. **F1** is "Latest linked In interview Questions.txt" and **F2** is "Linked In Interview Questions.txt".

**High-level system design (architecture, not code)**

- Design topic lists that include a parking lot, library management, chat app, payment system and similar (F1 lines 52–179, 473–548, 3202–3218, 3570–3576, 5475–5497). The parking lot question that asks for real logic is in the main list.
- BookMyShow (F1 3566), rules management system (F1 4671), alert monitoring system (F2 777), URL shortener (F1 3391, 3969, 5477), replay-safe data ingestion (F2 2544, 2815)
- Rate limiter for a huge or global system (F1 331, 1988, 3238, 3968, 5481, 6172, 6572, 6759). The version you would code is in the main list.
- Money-transfer API (F1 3180), Aggregator pattern for events that arrive out of order (F1 6854)

**Design principles and patterns (discussion only)**

- "Which design pattern fits this situation?" scenarios (F1 559–583) and SOLID principle scenarios (F1 4161–4175)
- Bird, FlyingBird and Penguin class hierarchy (F1 2671), payment types with OOP (F1 3089)
- Pattern names listed as topics: Factory, Singleton, Strategy, Observer, Adapter, Builder (F1 5298–5302, 5999–6005)

**"How do you implement…" questions about Spring and backend (usually answered by talking)**

- Global exception handling (F1 448, 4068), JWT login (F1 443, 4945), custom and @Query queries (F1 6608–6609), fetch a customer by ID (F2 157)
- Idempotent APIs and duplicate requests (F1 316, 3596; F2 2634–2653), optimistic and pessimistic locking (F1 3961, 3964)
- Outbox pattern (F1 5025, 5870), Saga pattern (F1 3001), distributed locks (F1 465, 5031, 5878), circuit breaker (F2 85), dead-letter queue and retries (F1 6865)
- Create a Kafka producer and consumer (F1 859–860)

**Predict the output (you read code, you do not write it)**

- try/catch/finally (F1 2470), `Double.MIN_VALUE > 0.0d` (F2 1534, 1958, 2952), Comparable with a TreeSet (F1 6500), multithreading output (F1 6517), 100 threads increasing one counter (F1 3472)

**Coding was mentioned, but no question was given**

- "Identify mistakes in a Spring Boot code snippet" (F1 4577), "SQL coding questions" (F1 4582), "Sorting techniques algorithm?" (F2 1477), "Thread-safe" (F2 863)

**Theory questions inside coding lists**

- map() vs flatMap() (F1 1484, 2411), WHERE vs HAVING and INNER vs LEFT JOIN (F1 1493–1494, 2420–2421), sequential vs parallel streams (F1 22), what a self join is (F1 2469; F2 1784)

**Large data and production scenarios**

- Process a 5 GB CSV file without running out of memory (F1 6173, 6573, 6746), add a column to a 300-million-row table (F1 5173), pagination for billions of rows (F1 3606)
- Database schema for a ride-sharing app (F1 219), which collections to use for the latest 100 events per user (F1 6726)
- Race conditions and safe account updates, asked as a discussion (F1 3161, 3946, 6906), CompletableFuture chaining as a topic only (F1 6367; F2 2138)

**Small tool questions**

- Convert old Java code to a lambda (F2 2086), verify in Mockito that a method was called twice (F2 1574), check a status code in Postman (F1 2104), write an XPath for an element that is not shown (F1 4220)

**Links only**

- A list of concurrency links, such as Producer–Consumer, thread-safe cache and blocking queue (F2 1410–1429). These three are in the main list because other posts ask for them.

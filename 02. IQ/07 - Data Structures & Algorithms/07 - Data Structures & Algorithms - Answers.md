# Java Interview Answers

**Category 7: Data Structures & Algorithms (75 Questions)**

# Questions

This set has **75 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

For each problem, explain your approach, handle edge cases, and state **time and space complexity**.

## Basic — strings, arrays, and numbers

**Q1.** Reverse a string without using a built-in reverse method.

**Q2.** Determine whether a string is a palindrome.

**Q3.** Determine whether two strings are anagrams.

**Q4.** Count character frequencies in a string and element frequencies in an array.

**Q5.** Find the first repeated and first non-repeated character in a string.

**Q6.** Remove duplicate characters from a string while preserving their original order.

**Q7.** Check whether a string contains only digits. Define how you handle an empty string.

**Q8.** Capitalize the first letter of each word in a sentence.

**Q9.** Parse `FIRSTNAME#MIDDLENAME#LASTNAME@AGE`, count and replace separators, change name capitalization, and reverse the first name.

**Q10.** Determine whether one string is a rotation of another.

**Q11.** Determine whether a number is prime.

**Q12.** Find the number of trailing zeroes in `n!` without calculating the factorial.

**Q13.** Find the minimum and maximum elements of an array in one traversal.

**Q14.** Find the second-largest distinct element in an array.

**Q15.** Find the missing number from an array containing distinct values from `1` to `n`, with exactly one missing.

**Q16.** Find duplicate elements in an array and return each duplicate once.

**Q17.** Move all zeroes to the end of an array while preserving the order of nonzero elements.

**Q18.** Rearrange an array so that even numbers appear before odd numbers. Discuss whether relative order must be preserved.

**Q19.** Rotate an array to the right by `k` positions.

**Q20.** Find the intersection of two arrays. Explain how your approach changes if duplicates must be retained.

## Intermediate — searching, windows, linked lists, and matrices

**Q21.** Sort an array without using a built-in sorting function. Explain your algorithm choice.

**Q22.** Find all unique pairs whose sum equals a target.

**Q23.** Find all unique triplets whose sum equals a target.

**Q24.** Merge two sorted arrays. Compare an auxiliary-array solution with an in-place approach under clearly stated storage constraints.

**Q25.** Find the kth-largest element in an unsorted array.

**Q26.** Search for a target in a rotated sorted array of distinct values in `O(log n)` time.

**Q27.** Find the first non-repeating number in a list containing one million integers.

**Q28.** Find the longest common prefix among a group of strings.

**Q29.** Find the longest substring without repeating characters.

**Q30.** Find the longest substring containing at most `k` distinct characters.

**Q31.** Find the maximum sum of any contiguous window of size `k`.

**Q32.** Find the maximum sum of any nonempty contiguous subarray.

**Q33.** Find the longest subarray whose sum equals `k`, allowing both positive and negative numbers.

**Q34.** Given daily stock prices, find the maximum profit from one purchase followed by one sale.

**Q35.** Merge overlapping intervals and calculate their total covered duration without double-counting overlaps.

**Q36.** Determine whether an expression containing brackets is balanced.

**Q37.** Reverse a singly linked list.

**Q38.** Swap adjacent linked-list nodes in pairs: `1 → 2 → 3 → 4 → 5` becomes `2 → 1 → 4 → 3 → 5`.

**Q39.** Merge two sorted linked lists.

**Q40.** Detect a cycle in a linked list and return the node where the cycle begins.

**Q41.** Partition a linked list into nodes containing odd and even values while preserving order within each group.

**Q42.** Perform level-order traversal of a binary tree.

**Q43.** Find the lowest common ancestor of two nodes in a binary tree.

**Q44.** Rotate an `n × n` matrix by 90 degrees in place.

**Q45.** Traverse a matrix in spiral order.

**Q46.** Given a matrix cell and radius `k`, calculate the sum within its surrounding square neighborhood, including diagonals and respecting matrix boundaries.

**Q47.** Implement an iterator that traverses a nested list as a flat sequence.

**Q48.** Given an unordered collection of order records, find the most recent order for each user.

## Advanced — backtracking, dynamic programming, graphs, and data-structure design

**Q49.** Generate all unique permutations of a string that may contain repeated characters.

**Q50.** Solve Combination Sum II: find unique combinations of positive integers that reach a target, using each input occurrence at most once.

**Q51.** Repeatedly reverse a number and add it to itself until a palindrome is reached. Handle overflow and a specified iteration limit.

**Q52.** Find the length of the longest increasing subsequence. Compare a straightforward solution with a more efficient approach.

**Q53.** Given coin denominations and a target amount, find the minimum number of coins required, or report that the amount cannot be formed.

**Q54.** Calculate how much rainwater can be trapped between bars of different heights.

**Q55.** Validate a bracket string containing `{`, `}`, and `*`, where `*` may represent an opening bracket, closing bracket, or an empty string.

**Q56.** Return the top `k` most frequent words, ordered by descending frequency and then ascending lexicographical order.

**Q57.** Continuously maintain the top `k` most frequent items in an incoming event stream.

**Q58.** Maintain the kth-largest number as new numbers arrive in a stream.

**Q59.** Maintain the median of a continuously growing stream of numbers.

**Q60.** Merge `k` sorted linked lists or sorted input streams efficiently.

**Q61.** Implement Dijkstra’s shortest-path algorithm for a graph with nonnegative edge weights.

**Q62.** Detect cycles in a directed service-dependency graph and identify references to nonexistent services.

**Q63.** Solve Word Ladder: find the shortest sequence of valid one-letter transformations between two words.

**Q64.** Determine whether a binary tree contains duplicate subtrees.

**Q65.** Serialize and deserialize a binary tree while preserving its structure and values.

**Q66.** Implement an LRU cache with `O(1)` lookup and update operations.

**Q67.** Implement an LFU cache with efficient lookup, update, and eviction. Specify how frequency ties are resolved.

**Q68.** Design a data structure supporting insertion, deletion, lookup, and uniformly random element selection in average `O(1)` time.

**Q69.** Implement a time-based key-value store that retrieves the latest value recorded at or before a requested timestamp.

**Q70.** Build an autocomplete data structure that returns suggestions for a prefix.

**Q71.** Design a dynamic leaderboard supporting score updates and top-`k` queries. Define how ties are handled.

**Q72.** Given login and logout timestamps, calculate the maximum number of simultaneously active users.

**Q73.** Maintain rolling event counts over a moving time window while efficiently expiring old events.

**Q74.** Given timestamped request latencies, find the longest interval satisfying an SLA threshold. Define how out-of-order events and gaps affect the result.

**Q75.** Implement a priority-based task scheduler. Define ordering for equal priorities and how you would prevent lower-priority tasks from starving.

---

# How to Answer a Coding Problem in an Interview

Every problem in this file follows the same order. Use the same order when you solve a problem live: it shows the interviewer how you think, not only what you type.

| Step | What you do | What you say out loud |
|---|---|---|
| 1. **Understand** | Restate the problem, ask about input size, duplicates, empty input, negative numbers | "Can the array be empty? Can values repeat?" |
| 2. **Example** | Work one small example by hand | "For `[2, 7, 11]` and target 9, the answer is 2 and 7." |
| 3. **Approach** | Start with the brute force, then improve it | "Brute force is O(n²). A HashMap makes it O(n)." |
| 4. **Picture** | Draw the data and move the pointers step by step | "Left is here, right is here, they swap..." |
| 5. **Code** | Write clean code with good names | Explain each block as you write it |
| 6. **Test** | Run your example and the edge cases through the code | "Empty input returns 0, one element returns itself." |
| 7. **Complexity** | State time and space | "O(n) time, O(n) extra space for the map." |

**Patterns that solve most problems**

| Pattern | Use it when | Problems in this file |
|---|---|---|
| **Two pointers** | Sorted data, pairs, reversing, partitioning | Q1, Q2, Q17, Q18, Q22, Q23, Q24 |
| **HashMap / HashSet** | "Have I seen this?", counting, grouping | Q3, Q4, Q5, Q16, Q22, Q33 |
| **Sliding window** | Longest or shortest contiguous part | Q29, Q30, Q31, Q73, Q74 |
| **Prefix sum** | Sums of ranges, subarray sum equals k | Q33, Q46 |
| **Binary search** | Sorted or "rotated sorted" data, answer in a range | Q26, Q52, Q69 |
| **Heap (PriorityQueue)** | Top k, kth largest, merging sorted lists | Q25, Q56-Q60, Q75 |
| **Stack** | Brackets, "next greater", undo | Q36, Q55 |
| **Linked-list pointers** | Reverse, merge, cycle | Q37-Q41 |
| **BFS / DFS** | Trees, graphs, shortest steps | Q42, Q43, Q61-Q65 |
| **Backtracking** | All permutations or combinations | Q49, Q50 |
| **Dynamic programming** | Best answer built from smaller answers | Q52, Q53, Q54 |

# Part 1: Basic — Strings, Arrays, and Numbers

## Q1. Reverse a string without using a built-in reverse method.

### Understand the problem

- Input: `"hello"` → Output: `"olleh"`.
- Ask: can the string be `null` or empty? Does it contain emojis or other characters that take two `char`s (surrogate pairs)?

### Approach: two pointers

Strings are immutable in Java, so copy the characters into a `char[]` and swap from both ends.

1. Put the characters in an array.
2. Place `left` at the start and `right` at the end.
3. Swap the two characters, then move `left` forward and `right` backward.
4. Stop when the pointers meet or cross.
5. Build a new string from the array.

### Picture

```text
Start:   h  e  l  l  o
         L           R      swap h and o

Step 1:  o  e  l  l  h
            L     R         swap e and l

Step 2:  o  l  l  e  h
               LR           L == R, stop

Result:  "olleh"
```

### Solution

```java
public static String reverse(String s) {
    if (s == null || s.length() < 2) {
        return s;                      // nothing to reverse
    }
    char[] chars = s.toCharArray();
    int left = 0;
    int right = chars.length - 1;
    while (left < right) {
        char temp = chars[left];
        chars[left] = chars[right];
        chars[right] = temp;
        left++;
        right--;
    }
    return new String(chars);
}
```

### Other ways and when to mention them

| Approach | Code idea | Note |
|---|---|---|
| Loop from the end into a `StringBuilder` | `sb.append(s.charAt(i))` for i from n-1 to 0 | Simple and readable |
| Recursion | `reverse(s.substring(1)) + s.charAt(0)` | O(n²) because of substring copies, and deep recursion can overflow the stack. Avoid it. |
| Two pointers on `char[]` | Shown above | Best: O(n), one array |

### Edge cases

- `null`, `""` and a single character: return as they are.
- **Emojis and some Asian characters** use two `char`s (a surrogate pair). Swapping single `char`s breaks them. A safe version works on **code points**:

```java
int[] cps = s.codePoints().toArray();
// reverse cps with the same two-pointer loop, then:
return new String(cps, 0, cps.length);
```

### Complexity

- **Time:** O(n). Each character is touched once.
- **Space:** O(n) for the `char[]` (unavoidable, because `String` cannot be changed in place).

## Q2. Determine whether a string is a palindrome.

### Understand the problem

A palindrome reads the same forward and backward: `"madam"`, `"racecar"`.

Ask: should we ignore case, spaces and punctuation? For `"A man, a plan, a canal: Panama"`, most interviewers expect **true**. Below, the method skips non-letters/digits and ignores case.

### Approach: two pointers from both ends

1. Put `left` at index 0 and `right` at the last index.
2. Move `left` forward while it points to a character we ignore. Do the same for `right`, moving backward.
3. Compare the two characters (lower-cased). If they differ, return `false`.
4. Move both pointers inward and repeat.
5. If the pointers meet without a mismatch, return `true`.

### Picture

```text
"Race car"      ignore case and the space

 R a c e _ c a r
 L             R    r == r  ok
   L         R      a == a  ok
     L     R        c == c  ok
       L R          e vs ' ' -> skip the space, R moves left
       LR           pointers meet -> true
```

### Solution

```java
public static boolean isPalindrome(String s) {
    if (s == null) {
        return false;
    }
    int left = 0;
    int right = s.length() - 1;
    while (left < right) {
        char a = s.charAt(left);
        char b = s.charAt(right);
        if (!Character.isLetterOrDigit(a)) {
            left++;
        } else if (!Character.isLetterOrDigit(b)) {
            right--;
        } else {
            if (Character.toLowerCase(a) != Character.toLowerCase(b)) {
                return false;
            }
            left++;
            right--;
        }
    }
    return true;
}
```

### Edge cases

- Empty string and a single character: palindromes (`true`).
- A string of only punctuation such as `",.!"`: `true` (nothing to compare).
- Number palindrome (`121`): either convert to a string, or reverse half of the number with `% 10` and compare (no extra memory).

### Complexity

- **Time:** O(n).
- **Space:** O(1). We do not build a cleaned copy of the string.

**Common mistake:** writing `new StringBuilder(s).reverse().toString().equals(s)`. It works, but it creates a copy (O(n) space), it does not ignore case or punctuation, and many interviewers ask you not to use built-in reverse.

## Q3. Determine whether two strings are anagrams.

### Understand the problem

Two strings are anagrams if they contain the same characters the same number of times: `"listen"` and `"silent"`.

Ask: is it case-sensitive? Do spaces count? Only `a-z`, or any Unicode?

### Approach 1: count characters (best)

1. If the lengths differ, return `false` immediately.
2. Make a count array of 26 slots (for `a`-`z`).
3. For each position `i`: add 1 for `s1[i]` and subtract 1 for `s2[i]`.
4. If every slot ends at 0, the strings are anagrams.

### Picture

```text
s1 = "listen", s2 = "silent"

i=0: +l -s     l:+1  s:-1
i=1: +i -i     i: 0
i=2: +s -l     s: 0  l: 0
i=3: +t -e     t:+1  e:-1
i=4: +e -n     e: 0  n:-1
i=5: +n -t     n: 0  t: 0

All counts are 0 -> anagrams
```

### Solution

```java
public static boolean isAnagram(String s1, String s2) {
    if (s1 == null || s2 == null || s1.length() != s2.length()) {
        return false;
    }
    int[] count = new int[26];
    for (int i = 0; i < s1.length(); i++) {
        count[s1.charAt(i) - 'a']++;
        count[s2.charAt(i) - 'a']--;
    }
    for (int c : count) {
        if (c != 0) {
            return false;
        }
    }
    return true;
}
```

For **any characters** (Unicode, upper case, digits), use a `HashMap<Character, Integer>` in place of the array:

```java
Map<Character, Integer> count = new HashMap<>();
for (char c : s1.toCharArray()) count.merge(c, 1, Integer::sum);
for (char c : s2.toCharArray()) {
    Integer left = count.merge(c, -1, Integer::sum);
    if (left < 0) return false;        // s2 has a character more often than s1
}
return true;                           // lengths are equal, so nothing is left over
```

### Approach 2: sort both and compare

`Arrays.sort(a1); Arrays.sort(a2); return Arrays.equals(a1, a2);` is short but costs **O(n log n)**.

### Complexity

| Approach | Time | Space |
|---|---|---|
| Count array | O(n) | O(1): 26 slots, fixed |
| HashMap | O(n) | O(k), k = distinct characters |
| Sort | O(n log n) | O(n) for the char arrays |

## Q4. Count character frequencies in a string and element frequencies in an array.

### Understand the problem

- `"banana"` → `b=1, a=3, n=2`.
- `[3, 1, 3, 2, 1, 3]` → `3=3, 1=2, 2=1`.

Ask: should the output keep the **order of first appearance**? If yes, use a `LinkedHashMap`.

### Approach

1. Create an empty map from item to count.
2. Walk through the input once.
3. For each item, add 1 to its count (start at 1 if not present).
4. Return the map.

### Picture

```text
"banana"

b -> {b=1}
a -> {b=1, a=1}
n -> {b=1, a=1, n=1}
a -> {b=1, a=2, n=1}
n -> {b=1, a=2, n=2}
a -> {b=1, a=3, n=2}
```

### Solution

```java
public static Map<Character, Integer> charFrequency(String s) {
    Map<Character, Integer> freq = new LinkedHashMap<>();   // keeps first-seen order
    for (char c : s.toCharArray()) {
        freq.merge(c, 1, Integer::sum);
    }
    return freq;
}

public static Map<Integer, Integer> elementFrequency(int[] nums) {
    Map<Integer, Integer> freq = new LinkedHashMap<>();
    for (int n : nums) {
        freq.merge(n, 1, Integer::sum);
    }
    return freq;
}
```

**With streams** (good to show you know them, but say the loop is clearer and faster):

```java
Map<Character, Long> freq = s.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(), LinkedHashMap::new, Collectors.counting()));
```

**When the range is small and known** (only `a`-`z`, or values 0-1000), an `int[]` is faster than a map: `count[c - 'a']++`.

### Complexity

- **Time:** O(n). Each `merge` is O(1) on average.
- **Space:** O(k), where k is the number of distinct items.

## Q5. Find the first repeated and first non-repeated character in a string.

### Understand the problem

For `"swiss"`:

- **First repeated** character = the first character that appears again **as we read** left to right. Reading `s`, `w`, `i`, `s`: the second `s` is the first repeat, so the answer is `s`.
- **First non-repeated** character = the first character whose **total** count is 1. Counts: `s=3, w=1, i=1`. The first with count 1 is `w`.

### Approach

**First repeated (one pass with a set)**

1. Keep a `Set` of characters seen so far.
2. For each character: if it is already in the set, return it; otherwise add it.

**First non-repeated (two passes)**

1. Pass 1: count every character.
2. Pass 2: walk the string again in order and return the first character with count 1.

### Picture

```text
"swiss"

First repeated:          First non-repeated:
s  seen={s}              counts: s=3 w=1 i=1
w  seen={s,w}            s -> 3  no
i  seen={s,w,i}          w -> 1  YES -> 'w'
s  already seen -> 's'
```

### Solution

```java
public static Character firstRepeated(String s) {
    Set<Character> seen = new HashSet<>();
    for (char c : s.toCharArray()) {
        if (!seen.add(c)) {            // add() returns false if c was already there
            return c;
        }
    }
    return null;                       // no repeats
}

public static Character firstNonRepeated(String s) {
    Map<Character, Integer> count = new HashMap<>();
    for (char c : s.toCharArray()) {
        count.merge(c, 1, Integer::sum);
    }
    for (char c : s.toCharArray()) {
        if (count.get(c) == 1) {
            return c;
        }
    }
    return null;                       // every character repeats
}
```

### Edge cases

- Empty string: both return `null` (or `Optional.empty()`, which is clearer for callers).
- All characters repeat (`"aabb"`): first non-repeated is `null`.
- Case: is `'A'` the same as `'a'`? Lower-case first if so.

### Complexity

- **Time:** O(n) for both.
- **Space:** O(k) for distinct characters (O(1) if limited to 26 letters).

**Follow-up:** "What if the characters come as a stream and you must answer at any time?" Keep a `LinkedHashMap<Character, Integer>` of counts, or a queue of candidates and remove the front while its count is more than 1. Each answer is then O(1) on average. Q27 uses this idea for numbers.

## Q6. Remove duplicate characters from a string while preserving their original order.

### Understand the problem

`"programming"` → `"progamin"`. Keep the **first** occurrence of each character.

### Approach

1. Keep a `Set` of characters already added.
2. Walk through the string.
3. If the character is not in the set, add it to the set **and** to the result.
4. Otherwise, skip it.

### Picture

```text
"programming"

p  new -> "p"
r  new -> "pr"
o  new -> "pro"
g  new -> "prog"
r  seen, skip
a  new -> "proga"
m  new -> "progam"
m  seen, skip
i  new -> "progami"
n  new -> "progamin"
g  seen, skip

Result: "progamin"
```

### Solution

```java
public static String removeDuplicates(String s) {
    Set<Character> seen = new HashSet<>();
    StringBuilder result = new StringBuilder();
    for (char c : s.toCharArray()) {
        if (seen.add(c)) {             // true only the first time
            result.append(c);
        }
    }
    return result.toString();
}
```

**Stream version:** `s.chars().distinct().collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append).toString()`. `distinct()` on an ordered stream keeps the first occurrence.

**Only lower-case letters?** Replace the set with `boolean[26]`. That is faster and uses fixed memory.

### Complexity

- **Time:** O(n).
- **Space:** O(n) for the result, O(k) for the set.

## Q7. Check whether a string contains only digits. Define how you handle an empty string.

### Understand the problem and decide the rules

This question is mostly about **stating the rules** before coding:

| Input | Our answer | Reason |
|---|---|---|
| `"12345"` | true | Only digits |
| `""` | **false** | No digits at all. A product ID or PIN must not be empty. State this choice. |
| `null` | false | Not a valid value |
| `"-12"`, `"1.5"`, `" 12"` | false | Sign, dot and space are not digits |
| `"١٢٣"` (Arabic-Indic digits) | depends | `Character.isDigit` says true. If you need only `0-9`, check `c >= '0' && c <= '9'`. |

Mathematically, "every character is a digit" is true for an empty string (there is no counter-example). That is why `"".chars().allMatch(Character::isDigit)` returns **true**. Most business rules want **false**, so handle empty input explicitly.

### Approach

1. If the string is `null` or empty, return `false`.
2. Check each character. If any character is outside `'0'`-`'9'`, return `false`.
3. Otherwise return `true`.

### Solution

```java
public static boolean isAllDigits(String s) {
    if (s == null || s.isEmpty()) {
        return false;                  // documented choice
    }
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c < '0' || c > '9') {      // ASCII digits only
            return false;
        }
    }
    return true;
}
```

**Other options and their traps:**

- `s.matches("\\d+")`: the `+` already rejects empty strings. Clean, but it compiles a regex on each call. For heavy use, keep a `static final Pattern DIGITS = Pattern.compile("[0-9]+")`.
- `Integer.parseInt(s)` inside try/catch: **wrong tool**. It accepts `"-12"` and `"+5"`, fails for `"99999999999"` (too big for an `int`), and uses exceptions for normal control flow.

### Complexity

- **Time:** O(n).
- **Space:** O(1).

## Q8. Capitalize the first letter of each word in a sentence.

### Understand the problem

`"hello   java  world"` → `"Hello   Java  World"`.

Ask: should the **rest of each word** become lower-case (`"jAVA"` → `"Java"`)? Should multiple spaces be kept? Keeping the original spacing is the safer default.

### Approach: capitalize a letter when the previous character was a space

1. Walk through the characters and remember whether the previous character was a space (start with "yes").
2. If the previous character was a space and this one is a letter, write it in upper case.
3. Otherwise, write it as it is.

### Picture

```text
"hello  java"

h  prev=space -> H
e  prev=h     -> e
l, l, o       -> l l o
' ' ' '       -> copy spaces
j  prev=space -> J
a, v, a       -> a v a

Result: "Hello  Java"
```

### Solution

```java
public static String capitalizeWords(String s) {
    if (s == null || s.isEmpty()) {
        return s;
    }
    StringBuilder sb = new StringBuilder(s.length());
    boolean startOfWord = true;
    for (char c : s.toCharArray()) {
        if (Character.isWhitespace(c)) {
            startOfWord = true;
            sb.append(c);
        } else if (startOfWord) {
            sb.append(Character.toUpperCase(c));
            startOfWord = false;
        } else {
            sb.append(c);              // or Character.toLowerCase(c) if required
        }
    }
    return sb.toString();
}
```

**Why not `split(" ")`?** Splitting on one space creates empty strings for double spaces and loses the original spacing. If you do split, use `split("\\s+")` and accept that the spacing changes.

### Complexity

- **Time:** O(n).
- **Space:** O(n) for the result.

## Q9. Parse `FIRSTNAME#MIDDLENAME#LASTNAME@AGE`, count and replace separators, change name capitalization, and reverse the first name.

### Understand the problem

Input: `"JOHN#RONALD#SMITH@42"`

Tasks:

1. Split into first, middle, last name and age.
2. Count the separators (`#` appears 2 times, `@` 1 time).
3. Replace the separators (for example `#` with a space and `@` with `, age `).
4. Change the names to "Title Case": `John Ronald Smith`.
5. Reverse the first name: `NHOJ` (or `Nhoj` after capitalizing).

Ask: can the middle name be missing (`JOHN##SMITH@42`)? Is age always a number? What should happen with bad input? The answer below **validates** the format and throws a clear error.

### Approach

1. Find the **last** `@`. The part after it is the age; the part before it holds the names.
2. Split the names part on `#` with limit `-1`, so an empty middle name is kept as `""`.
3. Validate: exactly 3 name parts, first and last not blank, age is 1-3 digits.
4. Count separators with a loop.
5. Build the outputs.

### Picture

```text
"JOHN#RONALD#SMITH@42"
                  ^ lastIndexOf('@') = 17

names = "JOHN#RONALD#SMITH"   age = "42"
split("#", -1) -> ["JOHN", "RONALD", "SMITH"]

Count:   '#' = 2, '@' = 1
Replace: "JOHN RONALD SMITH, age 42"
Title:   "John Ronald Smith"
Reverse first name: "JOHN" -> "NHOJ"
```

### Solution

```java
public record Person(String first, String middle, String last, int age) {

    public static Person parse(String input) {
        if (input == null) {
            throw new IllegalArgumentException("Input is null");
        }
        int at = input.lastIndexOf('@');
        if (at < 0) {
            throw new IllegalArgumentException("Missing '@' before age: " + input);
        }
        String[] names = input.substring(0, at).split("#", -1);
        String ageText = input.substring(at + 1);
        if (names.length != 3 || names[0].isBlank() || names[2].isBlank()) {
            throw new IllegalArgumentException("Expected FIRST#MIDDLE#LAST: " + input);
        }
        if (!ageText.matches("[0-9]{1,3}")) {
            throw new IllegalArgumentException("Bad age: " + ageText);
        }
        return new Person(names[0], names[1], names[2], Integer.parseInt(ageText));
    }

    public static Map<Character, Integer> countSeparators(String input) {
        Map<Character, Integer> counts = new LinkedHashMap<>();
        counts.put('#', 0);
        counts.put('@', 0);
        for (char c : input.toCharArray()) {
            counts.computeIfPresent(c, (k, v) -> v + 1);
        }
        return counts;
    }

    public static String replaceSeparators(String input) {
        return input.replace("#", " ").replace("@", ", age ");
    }

    public String titleCaseName() {
        return Stream.of(first, middle, last)
                .filter(n -> !n.isBlank())                  // skip a missing middle name
                .map(Person::titleCase)
                .collect(Collectors.joining(" "));
    }

    public String reversedFirstName() {
        return new StringBuilder(first).reverse().toString();   // or the Q1 loop
    }

    private static String titleCase(String word) {
        return Character.toUpperCase(word.charAt(0)) + word.substring(1).toLowerCase();
    }
}
```

**Using it:**

```java
String raw = "JOHN#RONALD#SMITH@42";
Person p = Person.parse(raw);
Person.countSeparators(raw);    // {#=2, @=1}
Person.replaceSeparators(raw);  // "JOHN RONALD SMITH, age 42"
p.titleCaseName();              // "John Ronald Smith"
p.reversedFirstName();          // "NHOJ"
```

### What makes this a lead-level answer

- **Parse once into a typed object** (`record Person`), then work on fields. Do not keep slicing the raw string in every method.
- **`split("#", -1)`**: without `-1`, Java drops trailing empty strings, so `"JOHN#RONALD#@42"` would silently give 2 parts.
- **`lastIndexOf('@')`** protects against an `@` inside a name, if that is allowed.
- **Validate and fail with a clear message** that includes the bad value.

### Complexity

O(n) time and O(n) space for the parts and results, where n is the input length.

## Q10. Determine whether one string is a rotation of another.

### Understand the problem

`"waterbottle"` is a rotation of `"erbottlewat"`: cut `"wat"` from the front and move it to the end.

### Approach: the doubling trick

If `s2` is a rotation of `s1`, then `s2` always appears **inside `s1 + s1`**.

1. If the lengths differ, return `false`.
2. Join `s1` with itself.
3. Check whether `s2` is a substring of the joined string.

### Picture

```text
s1      = "waterbottle"
s1 + s1 = "waterbottlewaterbottle"
                ^^^^^^^^^^^
                "erbottlewat" is inside -> rotation

Why it works: every rotation = (back part of s1) + (front part of s1),
and s1 + s1 contains every such pair side by side.
```

### Solution

```java
public static boolean isRotation(String s1, String s2) {
    if (s1 == null || s2 == null || s1.length() != s2.length()) {
        return false;
    }
    return (s1 + s1).contains(s2);
}
```

### Edge cases

- The **length check is required**: without it, `"wat"` would count as a rotation of `"waterbottle"`.
- Two empty strings: `true` (an empty string is a rotation of itself).
- Equal strings: `true` (rotation by 0).

### Complexity

- **Time:** `String.contains` is O(n·m) in the worst case in theory, usually fast in practice. Mention that **KMP** makes it guaranteed O(n).
- **Space:** O(n) for `s1 + s1`.

**Without the extra string:** try every rotation offset `k` and compare characters with `s1.charAt((k + i) % n)`. That uses O(1) space but O(n²) time in the worst case.

## Q11. Determine whether a number is prime.

### Understand the problem

A prime has exactly two divisors: 1 and itself. 2, 3, 5, 7, 11 are prime. 0, 1 and negative numbers are **not** prime.

### Approach: trial division up to the square root

If `n = a × b`, one of `a` or `b` must be **at most √n**. So we only test divisors up to √n.

1. If `n < 2`, return `false`.
2. If `n` is 2 or 3, return `true`.
3. If `n` is divisible by 2 or 3, return `false`.
4. Every other prime has the form `6k ± 1`. Test `i = 5, 7, 11, 13, 17, 19, ...` (step 6, testing `i` and `i + 2`) while `i * i <= n`.
5. If nothing divides `n`, it is prime.

### Picture

```text
n = 97,  sqrt(97) ~ 9.8

97 % 2 != 0, 97 % 3 != 0
i = 5:  97 % 5 = 2, 97 % 7 = 6     (5 and 7)
i = 11: 11 * 11 = 121 > 97 -> stop

No divisor found -> 97 is prime

Why only up to sqrt:  36 = 2*18 = 3*12 = 4*9 = 6*6
                      every pair has one number <= 6
```

### Solution

```java
public static boolean isPrime(long n) {
    if (n < 2) return false;
    if (n < 4) return true;                    // 2 and 3
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (long i = 5; i * i <= n; i += 6) {     // i*i avoids a slow Math.sqrt call
        if (n % i == 0 || n % (i + 2) == 0) {
            return false;
        }
    }
    return true;
}
```

### Follow-up: all primes up to N (Sieve of Eratosthenes)

When you need many primes (for example all primes below 1,000,000), testing each number is slow. Cross out multiples instead:

```java
public static List<Integer> primesUpTo(int n) {
    boolean[] composite = new boolean[n + 1];
    List<Integer> primes = new ArrayList<>();
    for (int i = 2; i <= n; i++) {
        if (!composite[i]) {
            primes.add(i);
            for (long j = (long) i * i; j <= n; j += i) {   // start at i*i
                composite[(int) j] = true;
            }
        }
    }
    return primes;
}
```

```text
n = 20
2: cross 4 6 8 10 12 14 16 18 20
3: cross 9 15                     (6, 12, 18 already crossed)
5: 25 > 20, nothing to cross
Primes: 2 3 5 7 11 13 17 19
```

### Complexity

| Method | Time | Space |
|---|---|---|
| Trial division | O(√n) | O(1) |
| Sieve | O(n log log n) for all numbers up to n | O(n) |

For huge numbers (cryptography), Java has `BigInteger.isProbablePrime(certainty)`.

## Q12. Find the number of trailing zeroes in `n!` without calculating the factorial.

### Understand the problem

`10! = 3,628,800` has **2** trailing zeroes. We cannot compute `100!` (it has 158 digits), so we count without multiplying.

### Approach: count the factors of 5

Each trailing zero comes from a factor **10 = 2 × 5**. There are always more 2s than 5s in `n!`, so the number of zeroes = the number of **5s** in the prime factors of `n!`.

- Every multiple of 5 gives one 5: `n / 5`.
- Every multiple of 25 gives one **extra** 5: `n / 25`.
- Every multiple of 125 gives another: `n / 125`, and so on.

1. Start with `count = 0`.
2. While `n > 0`: set `n = n / 5` and add `n` to `count`.

### Picture

```text
n = 100

100 / 5   = 20   (5, 10, 15, ..., 100 each give one 5)
100 / 25  = 4    (25, 50, 75, 100 give a second 5)
100 / 125 = 0    stop

Trailing zeroes = 20 + 4 = 24
```

### Solution

```java
public static int trailingZeroes(int n) {
    int count = 0;
    while (n > 0) {
        n /= 5;            // dividing n (not growing a power of 5) avoids overflow
        count += n;
    }
    return count;
}
```

### Edge cases

- `n = 0` or `n < 5`: 0 zeroes (`0! = 1`).
- Negative `n`: factorial is undefined. Throw `IllegalArgumentException`.
- **Overflow trap:** a loop like `for (int p = 5; p <= n; p *= 5)` can overflow `p` for large `n`. Dividing `n` avoids that.

### Complexity

- **Time:** O(log₅ n).
- **Space:** O(1).

## Q13. Find the minimum and maximum elements of an array in one traversal.

### Approach

1. Set `min` and `max` to the first element.
2. Walk through the rest. If an element is smaller than `min`, update `min`. If it is larger than `max`, update `max`.

**Fewer comparisons (pair trick):** compare elements **in pairs** first. The smaller of the pair is compared only with `min`, and the larger only with `max`. That is 3 comparisons per 2 elements (about 1.5n) instead of 2n. Mention it, but the simple loop is what most interviewers expect.

### Picture

```text
[4, 9, -2, 7, 15, 3]

start        min=4   max=4
9            min=4   max=9
-2           min=-2  max=9
7            min=-2  max=9
15           min=-2  max=15
3            min=-2  max=15
```

### Solution

```java
public record MinMax(int min, int max) {}

public static MinMax minMax(int[] a) {
    if (a == null || a.length == 0) {
        throw new IllegalArgumentException("Array must not be empty");
    }
    int min = a[0];
    int max = a[0];
    for (int i = 1; i < a.length; i++) {
        if (a[i] < min) {
            min = a[i];
        } else if (a[i] > max) {      // a value cannot be both a new min and a new max
            max = a[i];
        }
    }
    return new MinMax(min, max);
}
```

### Edge cases

- **Empty array:** there is no answer, so throw an exception or return `Optional`. Starting `min` at `Integer.MAX_VALUE` silently returns a fake answer for empty input.
- **One element:** min and max are the same.
- **All equal:** same value for both.

### Complexity

- **Time:** O(n), one pass.
- **Space:** O(1).

`IntStream.of(a).summaryStatistics()` gives min, max, average and count in one pass, which is useful in real code.

## Q14. Find the second-largest distinct element in an array.

### Understand the problem

- `[10, 5, 10, 8]` → **8** (the second largest **distinct** value; the duplicate 10 does not count).
- `[7, 7, 7]` → no answer.

### Approach: track the top two in one pass

1. Keep `first` (largest) and `second` (second largest), both "not set" at the start.
2. For each value `x` bigger than `first`: the old `first` becomes `second`, and `x` becomes `first`.
3. Otherwise, if `x` is below `first` but above `second`: `x` becomes `second`.
4. If `x` equals `first`, ignore it. This is what makes the answer **distinct**.
5. If `second` was never set, there is no answer.

### Picture

```text
[10, 5, 10, 8]

x=10   first=10   second=none
x=5    first=10   second=5
x=10   equal to first, ignore
x=8    8 < 10 and 8 > 5  -> second=8

Answer: 8
```

### Solution

```java
public static OptionalInt secondLargest(int[] a) {
    long first = Long.MIN_VALUE;      // long, so a real Integer.MIN_VALUE still counts
    long second = Long.MIN_VALUE;
    for (int x : a) {
        if (x > first) {
            second = first;
            first = x;
        } else if (x < first && x > second) {
            second = x;
        }
    }
    return second == Long.MIN_VALUE ? OptionalInt.empty() : OptionalInt.of((int) second);
}
```

**Why `long` sentinels?** If we used `Integer.MIN_VALUE` as "not set", then for `[5, Integer.MIN_VALUE]` we could not tell "not set" from a real value. Starting below every possible `int` avoids that.

### Other approaches

| Approach | Time | Comment |
|---|---|---|
| Sort, then scan from the end for a different value | O(n log n) | Simple but slower |
| `TreeSet`, then `lower(last())` | O(n log n) | Readable |
| One pass with two variables | **O(n)** | Best |

**Generalisation:** for the kth largest, use a min-heap of size k (see Q25).

### Complexity

- **Time:** O(n).
- **Space:** O(1).

## Q15. Find the missing number from an array containing distinct values from `1` to `n`, with exactly one missing.

### Understand the problem

`[1, 2, 4, 5]` with `n = 5` → missing **3**. The array has `n - 1` elements.

### Approach 1: expected sum minus actual sum

1. The sum of 1 to n is `n × (n + 1) / 2`.
2. Subtract every element.
3. What remains is the missing number.

Use `long` for the sum: for n = 100,000, `n × (n + 1)` is about 10 billion, which overflows an `int`.

### Approach 2: XOR (no overflow at all)

`x ^ x = 0` and `x ^ 0 = x`. XOR all numbers 1 to n **and** all array elements. Every number present appears twice and cancels out; only the missing number is left.

### Picture

```text
n = 5, array = [1, 2, 4, 5]

Sum method:  1+2+3+4+5 = 15
             1+2+4+5   = 12
             15 - 12   = 3

XOR method:  (1^2^3^4^5) ^ (1^2^4^5)
           = (1^1) ^ (2^2) ^ 3 ^ (4^4) ^ (5^5)
           = 0 ^ 0 ^ 3 ^ 0 ^ 0 = 3
```

### Solution

```java
public static int missingBySum(int[] a) {
    int n = a.length + 1;
    long expected = (long) n * (n + 1) / 2;
    long actual = 0;
    for (int x : a) {
        actual += x;
    }
    return (int) (expected - actual);
}

public static int missingByXor(int[] a) {
    int n = a.length + 1;
    int xor = 0;
    for (int i = 1; i <= n; i++) {
        xor ^= i;
    }
    for (int x : a) {
        xor ^= x;
    }
    return xor;
}
```

### Edge cases and follow-ups

- Empty array: n = 1, so the missing number is 1.
- Missing number is `n` itself (`[1, 2, 3, 4]`): both methods return 5 correctly.
- **Two missing numbers:** use the sum and the sum of squares (two equations), or XOR and split the numbers by one set bit.
- **Unsorted with duplicates?** The question rules this out. If allowed, use a `boolean[]` of seen values.

### Complexity

- **Time:** O(n).
- **Space:** O(1).

## Q16. Find duplicate elements in an array and return each duplicate once.

### Understand the problem

`[4, 3, 2, 7, 8, 2, 3, 1, 3]` → `[3, 2]` (3 appears three times but is reported once).

Ask: should the output keep the order in which duplicates were found? Can we change the input array?

### Approach: two sets

1. `seen` holds every value seen so far.
2. `dups` (a `LinkedHashSet`, to keep order) holds values seen more than once.
3. For each value: if `seen.add(x)` returns `false`, the value is a duplicate, so add it to `dups`. A set ignores the second add, so each duplicate is reported once.

### Picture

```text
[4, 3, 2, 7, 8, 2, 3, 1, 3]

4 new     seen={4}
3 new     seen={4,3}
2 new     seen={4,3,2}
7, 8 new
2 again   dups={2}
3 again   dups={2,3}
1 new
3 again   dups={2,3}  (already there)

Result: [2, 3]
```

### Solution

```java
public static List<Integer> findDuplicates(int[] a) {
    Set<Integer> seen = new HashSet<>();
    Set<Integer> dups = new LinkedHashSet<>();
    for (int x : a) {
        if (!seen.add(x)) {
            dups.add(x);
        }
    }
    return new ArrayList<>(dups);
}
```

### Variant with O(1) extra space

If the values are in the range `1..n` (n = array length) **and** we may modify the array, use the array itself as a "seen" marker: for value `v`, flip the sign of `a[v - 1]`. If it is already negative, `v` was seen before.

```java
public static List<Integer> findDuplicatesInPlace(int[] a) {   // values in 1..n
    List<Integer> result = new ArrayList<>();
    for (int i = 0; i < a.length; i++) {
        int v = Math.abs(a[i]);
        if (a[v - 1] < 0) {
            if (!result.contains(v)) result.add(v);   // fine when few duplicates
        } else {
            a[v - 1] = -a[v - 1];
        }
    }
    return result;
}
```

Say clearly that this changes the caller's array, which is often not acceptable in production code.

### Complexity

| Approach | Time | Space |
|---|---|---|
| Two sets | O(n) | O(n) |
| Sort then compare neighbours | O(n log n) | O(1) to O(n), depends on the sort |
| Sign marking (range 1..n) | O(n) | O(1) extra, but it modifies the input |

## Q17. Move all zeroes to the end of an array while preserving the order of nonzero elements.

### Understand the problem

`[0, 1, 0, 3, 12]` → `[1, 3, 12, 0, 0]`. Do it **in place**.

### Approach: a "write" pointer

1. `write` marks where the next nonzero value should go (starts at 0).
2. Walk through the array with `read`. For each nonzero value, swap it into position `write` and move `write` forward.
3. Zeroes end up behind the nonzero values automatically.

### Picture

```text
[0, 1, 0, 3, 12]
 W
 R   0 -> skip

[0, 1, 0, 3, 12]
 W  R   1 nonzero -> swap a[0], a[1]
[1, 0, 0, 3, 12]   W=1

[1, 0, 0, 3, 12]
    W  R   0 -> skip

[1, 0, 0, 3, 12]
    W     R   3 nonzero -> swap a[1], a[3]
[1, 3, 0, 0, 12]   W=2

[1, 3, 0, 0, 12]
       W      R   12 nonzero -> swap a[2], a[4]
[1, 3, 12, 0, 0]   W=3   done
```

### Solution

```java
public static void moveZeroes(int[] a) {
    int write = 0;
    for (int read = 0; read < a.length; read++) {
        if (a[read] != 0) {
            if (read != write) {          // skip useless self-swaps
                int t = a[write];
                a[write] = a[read];
                a[read] = t;
            }
            write++;
        }
    }
}
```

### Why the order is preserved

Nonzero values are written to `write` in the same order in which `read` finds them. `write` never passes `read`, so nothing is overwritten before it is read.

### Complexity

- **Time:** O(n), one pass.
- **Space:** O(1).

## Q18. Rearrange an array so that even numbers appear before odd numbers. Discuss whether relative order must be preserved.

### First, ask the key question

"Must the even numbers keep their original order among themselves (and the odd numbers too)?" The answer changes the algorithm:

| Requirement | Best approach | Time | Space |
|---|---|---|---|
| Order does **not** matter | Two pointers from both ends (like quicksort's partition) | O(n) | O(1) |
| Order **must** be kept (stable) | Copy into a new array: evens first, then odds | O(n) | O(n) |
| Stable **and** in place | Insertion-style shifting | O(n²) | O(1) |

### Approach A: unstable, in place (two pointers)

1. `left` starts at the beginning, `right` at the end.
2. Move `left` forward while it points to an even number.
3. Move `right` backward while it points to an odd number.
4. If `left < right`, swap them (an odd number on the left goes right, an even number on the right goes left).
5. Repeat until the pointers cross.

### Picture

```text
[3, 8, 5, 12, 7, 6]
 L               R     L stops at 3 (odd), R stops at 6 (even) -> swap

[6, 8, 5, 12, 7, 3]
    L         R        move both inward
       L  R            L skips 8, stops at 5 (odd)
                       R skips 7, stops at 12 (even) -> swap

[6, 8, 12, 5, 7, 3]
        R  L           pointers crossed -> done

Evens: 6 8 12 | Odds: 5 7 3   (odd order changed from 3,5,7)
```

### Solution A

```java
public static void evensFirstUnstable(int[] a) {
    int left = 0;
    int right = a.length - 1;
    while (left < right) {
        while (left < right && a[left] % 2 == 0) left++;
        while (left < right && a[right] % 2 != 0) right--;
        if (left < right) {
            int t = a[left];
            a[left] = a[right];
            a[right] = t;
            left++;
            right--;
        }
    }
}
```

### Approach B: stable (keeps the order)

```java
public static int[] evensFirstStable(int[] a) {
    int[] result = new int[a.length];
    int i = 0;
    for (int x : a) if (x % 2 == 0) result[i++] = x;    // first pass: evens
    for (int x : a) if (x % 2 != 0) result[i++] = x;    // second pass: odds
    return result;
}
```

`[3, 8, 5, 12, 7, 6]` → `[8, 12, 6, 3, 5, 7]`: both groups keep their original order.

### Edge case: negative numbers

`-3 % 2` is **-1** in Java, not 1. So never test oddness with `x % 2 == 1`; use `x % 2 != 0` (or `(x & 1) == 1`, which works for negatives too).

## Q19. Rotate an array to the right by `k` positions.

### Understand the problem

`[1, 2, 3, 4, 5, 6, 7]`, k = 3 → `[5, 6, 7, 1, 2, 3, 4]`.

Ask: can k be larger than the array length? (Yes, usually. Rotating by n changes nothing, so use `k % n`.)

### Approach: three reversals (in place)

1. `k = k % n`.
2. Reverse the **whole** array.
3. Reverse the **first k** elements.
4. Reverse the **remaining n - k** elements.

### Picture

```text
[1, 2, 3, 4, 5, 6, 7],  k = 3

Reverse all:          [7, 6, 5, 4, 3, 2, 1]
Reverse first 3:      [5, 6, 7, 4, 3, 2, 1]
                       -------
Reverse last 4:       [5, 6, 7, 1, 2, 3, 4]
                                ----------
Done: the last 3 elements moved to the front, order kept.
```

### Solution

```java
public static void rotateRight(int[] a, int k) {
    int n = a.length;
    if (n == 0) return;
    k = ((k % n) + n) % n;          // handles k > n and negative k (left rotation)
    reverse(a, 0, n - 1);
    reverse(a, 0, k - 1);
    reverse(a, k, n - 1);
}

private static void reverse(int[] a, int from, int to) {
    while (from < to) {
        int t = a[from];
        a[from++] = a[to];
        a[to--] = t;
    }
}
```

### Other approaches

| Approach | Time | Space | Comment |
|---|---|---|---|
| Rotate by one, k times | O(n·k) | O(1) | Too slow for big k |
| Copy to new array: `b[(i + k) % n] = a[i]` | O(n) | O(n) | Easy, clear |
| Three reversals | O(n) | O(1) | Best for in place |

`Collections.rotate(list, k)` does this for a `List`.

## Q20. Find the intersection of two arrays. Explain how your approach changes if duplicates must be retained.

### Understand the problem: two different questions

```text
a = [1, 2, 2, 3, 4],  b = [2, 2, 2, 4, 5]

Unique intersection:             [2, 4]
Intersection keeping duplicates: [2, 2, 4]   (2 appears min(2, 3) = 2 times)
```

### Approach 1: unique values (set)

1. Put all values of the **smaller** array into a set (less memory).
2. Walk through the other array. If a value is in the set, add it to the result and **remove it from the set**, so it is reported once.

### Approach 2: keep duplicates (count map)

1. Count each value of the smaller array in a map.
2. Walk through the other array. If the count for a value is above 0, add the value to the result and reduce the count by 1.

### Picture (keep duplicates)

```text
count(a) = {1:1, 2:2, 3:1, 4:1}

b = 2 -> count 2>0, take it   result=[2]     {2:1}
b = 2 -> count 1>0, take it   result=[2,2]   {2:0}
b = 2 -> count 0, skip
b = 4 -> count 1>0, take it   result=[2,2,4] {4:0}
b = 5 -> not present, skip
```

### Solution

```java
public static List<Integer> intersectUnique(int[] a, int[] b) {
    // build the set from the smaller
    if (a.length > b.length) return intersectUnique(b, a);
    Set<Integer> set = new HashSet<>();
    for (int x : a) set.add(x);
    List<Integer> result = new ArrayList<>();
    for (int x : b) {
        if (set.remove(x)) {              // remove() returns true only the first time
            result.add(x);
        }
    }
    return result;
}

public static List<Integer> intersectWithDuplicates(int[] a, int[] b) {
    if (a.length > b.length) return intersectWithDuplicates(b, a);
    Map<Integer, Integer> count = new HashMap<>();
    for (int x : a) count.merge(x, 1, Integer::sum);
    List<Integer> result = new ArrayList<>();
    for (int x : b) {
        Integer c = count.get(x);
        if (c != null && c > 0) {
            result.add(x);
            count.put(x, c - 1);
        }
    }
    return result;
}
```

### If both arrays are already sorted: two pointers, no extra memory

```java
int i = 0, j = 0;
while (i < a.length && j < b.length) {
    if (a[i] < b[j]) i++;
    else if (a[i] > b[j]) j++;
    else { result.add(a[i]); i++; j++; }      // keeps duplicates
}
```

For unique output, skip the value when it equals the last value added.

### Complexity

| Approach | Time | Space |
|---|---|---|
| Set or map | O(n + m) | O(min(n, m)) |
| Sort both, then two pointers | O(n log n + m log m) | O(1) extra after sorting |
| Already sorted | O(n + m) | O(1) |

**Follow-up: "One array is huge and on disk, the other is small."** Load the small one into a map and **stream** the big one through it. If both are huge, sort them externally and merge with two pointers.

# Part 2: Intermediate — Searching, Windows, Linked Lists, and Matrices

## Q21. Sort an array without using a built-in sorting function. Explain your algorithm choice.

### First, explain the choice

An interviewer wants to hear **why** you pick an algorithm, not only the code.

| Algorithm | Best | Average | Worst | Extra space | Stable? | When to pick it |
|---|---|---|---|---|---|---|
| Bubble / Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | Tiny or almost-sorted arrays |
| **Merge sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | **Yes** | Guaranteed speed, stable, linked lists, external sorting of big files |
| **Quick sort** | O(n log n) | O(n log n) | O(n²) | O(log n) stack | No | Fast in practice on arrays, in place |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Guaranteed speed with no extra memory |
| Counting sort | O(n + k) | O(n + k) | O(n + k) | O(k) | Yes | Small value range (ages, marks 0-100) |

**What Java itself uses:** `Arrays.sort(int[])` uses **Dual-Pivot Quicksort** (primitives do not need stability). `Arrays.sort(Object[])` and `List.sort` use **TimSort**, a stable merge/insertion hybrid, because sorting objects must keep the order of equal elements.

**My default answer:** merge sort, because its O(n log n) is guaranteed and it is stable. If memory is tight, quicksort with a **random pivot**, which makes the O(n²) case very unlikely.

### Merge sort: steps

1. If the part has 0 or 1 elements, it is already sorted.
2. Split it into two halves.
3. Sort each half (recursively).
4. Merge the two sorted halves: repeatedly take the smaller front element.

### Picture

```text
                 [38, 27, 43, 3, 9, 82, 10]
                  /                      \
          [38, 27, 43]                [3, 9, 82, 10]
           /       \                    /         \
        [38]    [27, 43]            [3, 9]      [82, 10]
                 /    \             /    \       /    \
               [27]  [43]         [3]   [9]   [82]   [10]
     ---------------------- merge back up ----------------------
        [38]    [27, 43]            [3, 9]      [10, 82]
          \       /                    \         /
         [27, 38, 43]                [3, 9, 10, 82]
                  \                      /
                 [3, 9, 10, 27, 38, 43, 82]

Merging [27, 38, 43] and [3, 9, 10, 82]:
  3 < 27 -> take 3      9 < 27 -> take 9      10 < 27 -> take 10
  27 < 82 -> take 27    38 -> take 38         43 -> take 43
  left side empty -> copy 82
```

### Solution: merge sort

```java
public static void mergeSort(int[] a) {
    if (a.length < 2) return;
    int[] buffer = new int[a.length];          // one buffer, reused by every merge
    sort(a, buffer, 0, a.length - 1);
}

private static void sort(int[] a, int[] buf, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;              // avoids int overflow of (lo + hi)
    sort(a, buf, lo, mid);
    sort(a, buf, mid + 1, hi);
    if (a[mid] <= a[mid + 1]) return;          // already in order: skip the merge
    merge(a, buf, lo, mid, hi);
}

private static void merge(int[] a, int[] buf, int lo, int mid, int hi) {
    System.arraycopy(a, lo, buf, lo, hi - lo + 1);
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi) {
        a[k++] = (buf[i] <= buf[j]) ? buf[i++] : buf[j++];   // <= keeps it stable
    }
    while (i <= mid) a[k++] = buf[i++];
    // anything left on the right side is already in place
}
```

### Solution: quicksort (in place, random pivot)

```java
public static void quickSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    quickSort(a, lo, p - 1);
    quickSort(a, p + 1, hi);
}

private static int partition(int[] a, int lo, int hi) {
    int r = ThreadLocalRandom.current().nextInt(lo, hi + 1);
    swap(a, r, hi);                            // random pivot moved to the end
    int pivot = a[hi];
    int store = lo;
    for (int i = lo; i < hi; i++) {
        if (a[i] < pivot) swap(a, i, store++);
    }
    swap(a, store, hi);                        // pivot goes to its final place
    return store;
}

private static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

### Complexity summary

Merge sort: O(n log n) time always, O(n) extra space. Quicksort: O(n log n) average, O(n²) worst, O(log n) stack space on average.

## Q22. Find all unique pairs whose sum equals a target.

### Understand the problem

`[1, 5, 7, -1, 5, 3]`, target 6 → **`(-1, 7)`, `(1, 5)`**. The pair `(1, 5)` is reported once even though 5 appears twice. `(3, 3)` is not a pair, because there is only one 3.

Ask: unique by **value** or by **index**? Can an element pair with itself? Here: unique value pairs, each element used once per pair.

### Approach A: sort + two pointers (natural for "unique")

1. Sort the array.
2. `left` at the start, `right` at the end.
3. If `a[left] + a[right]` equals the target, record the pair, then move **both** pointers past any repeats of those values.
4. If the sum is too small, move `left` right (to a bigger value).
5. If the sum is too big, move `right` left.

### Picture

```text
sorted: [-1, 1, 3, 5, 5, 7]   target = 6

         [-1, 1, 3, 5, 5, 7]
           L              R    -1 + 7 = 6 -> pair (-1, 7), move both

         [-1, 1, 3, 5, 5, 7]
              L        R       1 + 5 = 6  -> pair (1, 5), move both
                               R skips BOTH 5s, so (1, 5) is not found twice

         [-1, 1, 3, 5, 5, 7]
                 LR            pointers meet -> stop

Pairs: (-1, 7), (1, 5)
```

### Solution A

```java
public static List<int[]> pairsWithSum(int[] input, int target) {
    int[] a = input.clone();                   // do not reorder the caller's array
    Arrays.sort(a);
    List<int[]> pairs = new ArrayList<>();
    int left = 0, right = a.length - 1;
    while (left < right) {
        // long: avoids overflow near Integer.MAX_VALUE
        long sum = (long) a[left] + a[right];
        if (sum == target) {
            pairs.add(new int[] {a[left], a[right]});
            int lv = a[left], rv = a[right];
            while (left < right && a[left] == lv) left++;
            while (left < right && a[right] == rv) right--;
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }
    return pairs;
}
```

### Approach B: HashSet in one pass (no sorting)

```java
public static Set<List<Integer>> pairsWithSumHash(int[] a, int target) {
    Set<Integer> seen = new HashSet<>();
    Set<List<Integer>> pairs = new LinkedHashSet<>();
    for (int x : a) {
        int need = target - x;
        if (seen.contains(need)) {
            pairs.add(List.of(Math.min(x, need), Math.max(x, need)));  // normalised order
        }
        seen.add(x);
    }
    return pairs;
}
```

Store each pair in **sorted order** (smaller first), so `(5, 1)` and `(1, 5)` count as the same pair.

### Complexity

| Approach | Time | Space |
|---|---|---|
| Brute force (every pair) | O(n²) | O(1) |
| Sort + two pointers | O(n log n) | O(1) extra (plus the copy) |
| HashSet | O(n) | O(n) |

## Q23. Find all unique triplets whose sum equals a target.

### Understand the problem

`[-1, 0, 1, 2, -1, -4]`, target 0 → `[-1, -1, 2]` and `[-1, 0, 1]`. No triplet may appear twice.

### Approach: fix one number, then solve "pair sum" with two pointers

1. Sort the array.
2. For each index `i`, fix `a[i]` as the first number. Skip `i` if `a[i]` equals `a[i - 1]` (same first number gives the same triplets).
3. Look for pairs in the part to the right of `i` that sum to `target - a[i]`, using two pointers (as in Q22).
4. After finding a triplet, move both pointers past duplicates.

### Picture

```text
sorted: [-4, -1, -1, 0, 1, 2]   target 0

i=0 (-4): need 4 from [-1,-1,0,1,2]   max pair is 1+2=3 -> none
i=1 (-1): need 1 from [-1, 0, 1, 2]
          L=-1 R=2   sum 1  -> [-1,-1,2]  move both
          L=0  R=1   sum 1  -> [-1,0,1]   move both, they meet
i=2 (-1): same as a[1] -> skip (would repeat the same triplets)
i=3 (0):  need 0 from [1, 2]   1+2=3 > 0, R moves, meet -> none

Result: [-1,-1,2], [-1,0,1]
```

### Solution

```java
public static List<List<Integer>> threeSum(int[] input, int target) {
    int[] a = input.clone();
    Arrays.sort(a);
    List<List<Integer>> result = new ArrayList<>();
    for (int i = 0; i < a.length - 2; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;        // skip a repeated first number
        int left = i + 1, right = a.length - 1;
        while (left < right) {
            long sum = (long) a[i] + a[left] + a[right];
            if (sum == target) {
                result.add(List.of(a[i], a[left], a[right]));
                while (left < right && a[left] == a[left + 1]) left++;
                while (left < right && a[right] == a[right - 1]) right--;
                left++;
                right--;
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
    }
    return result;
}
```

### Complexity

- **Time:** O(n²): the outer loop runs n times and each two-pointer scan is O(n). Sorting O(n log n) is smaller.
- **Space:** O(1) extra apart from the output and the sorted copy.

Brute force with three loops is O(n³) and needs a set to remove duplicate triplets. **Pattern to remember:** k-sum = sort + fix (k - 2) numbers + two pointers, which gives O(n^(k-1)).

## Q24. Merge two sorted arrays. Compare an auxiliary-array solution with an in-place approach under clearly stated storage constraints.

### Version 1: a new result array (no storage limit)

1. Create `result` of size `n + m`.
2. Keep `i` in `a` and `j` in `b`.
3. Copy the smaller of `a[i]` and `b[j]` into `result`, and move that pointer.
4. When one array runs out, copy the rest of the other.

```java
public static int[] merge(int[] a, int[] b) {
    int[] result = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) {
        result[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
    }
    while (i < a.length) result[k++] = a[i++];
    while (j < b.length) result[k++] = b[j++];
    return result;
}
```

O(n + m) time, O(n + m) space.

### Version 2: in place when `a` has spare room at the end (the classic constraint)

"`a` has length n + m. Its first n slots hold sorted values and the last m slots are empty. Merge `b` into `a` without another array."

**Key idea: fill from the back.** The largest values go to the end, where the slots are empty, so nothing useful is overwritten.

1. `i` = last real value of `a` (n - 1), `j` = last value of `b` (m - 1), `k` = last slot of `a` (n + m - 1).
2. Put the larger of `a[i]` and `b[j]` at `a[k]`, then move that pointer and `k` back.
3. When `b` is used up, stop: the rest of `a` is already in place.

### Picture

```text
a = [1, 3, 5, _, _, _]   n = 3
b = [2, 4, 6]            m = 3

          i        k             j
a = [1, 3, 5, _, _, _]   b=[2,4,6]   6 > 5 -> a[5]=6
       i        k             j
a = [1, 3, 5, _, _, 6]   b=[2,4,6]   5 > 4 -> a[4]=5
       i     k                j
a = [1, 3, 5, _, 5, 6]   b=[2,4,6]   4 > 3 -> a[3]=4
       i  k                 j
a = [1, 3, 5, 4, 5, 6]   b=[2,4,6]   3 > 2 -> a[2]=3
    i  k                    j
a = [1, 3, 3, 4, 5, 6]   b=[2,4,6]   2 > 1 -> a[1]=2
    i                    (b used up)
a = [1, 2, 3, 4, 5, 6]   done
```

### Solution

```java
public static void mergeInto(int[] a, int n, int[] b, int m) {
    int i = n - 1, j = m - 1, k = n + m - 1;
    while (j >= 0) {                          // only b's values still need placing
        if (i >= 0 && a[i] > b[j]) {
            a[k--] = a[i--];
        } else {
            a[k--] = b[j--];
        }
    }
}
```

### Version 3: truly in place with no spare room (two separate full arrays)

"Keep the smallest n values in `a` and the rest in `b`, both sorted, with O(1) extra space." Options:

- **Swap and re-sort:** compare `a[n-1-x]` with `b[x]` and swap while the `a` value is larger, then sort both arrays. O((n + m) log(n + m)) time, O(1) space.
- **Gap method (Shell-sort style):** compare elements a "gap" apart across both arrays and shrink the gap by half each round. Same complexity, no sort calls.

### Comparison

| Constraint | Method | Time | Extra space |
|---|---|---|---|
| Memory is fine | New array | O(n + m) | O(n + m) |
| `a` has m empty slots at the end | Fill from the back | O(n + m) | **O(1)** |
| No spare room, O(1) memory required | Swap + sort, or gap method | O((n+m) log(n+m)) | O(1) |

Lead-level point: in real systems the "spare room" version is common (merging into a pre-sized buffer). The no-room version trades time for memory and is rarely worth it unless memory is the true limit.

## Q25. Find the kth-largest element in an unsorted array.

### Understand the problem

`[3, 2, 1, 5, 6, 4]`, k = 2 → **5**. "kth largest" counts duplicates: in `[3, 3, 2]` the 2nd largest is 3.

### Approach A: min-heap of size k (best general answer)

1. Keep a **min-heap** (`PriorityQueue`) holding the k largest values seen so far. Its top is the **smallest** of those k.
2. Add each value. If the heap grows above k, remove the top (the smallest).
3. At the end, the top is the kth largest.

### Picture

```text
[3, 2, 1, 5, 6, 4], k = 2     heap shown smallest first

3 -> [3]
2 -> [2, 3]
1 -> [1, 2, 3]  size 3 > 2, remove 1 -> [2, 3]
5 -> [2, 3, 5]  remove 2 -> [3, 5]
6 -> [3, 5, 6]  remove 3 -> [5, 6]
4 -> [4, 5, 6]  remove 4 -> [5, 6]

Top of heap = 5 = 2nd largest
```

### Solution A

```java
public static int kthLargest(int[] a, int k) {
    if (k < 1 || k > a.length) throw new IllegalArgumentException("bad k: " + k);
    PriorityQueue<Integer> heap = new PriorityQueue<>(k + 1);   // min-heap
    for (int x : a) {
        heap.offer(x);
        if (heap.size() > k) {
            heap.poll();                      // drop the smallest
        }
    }
    return heap.peek();
}
```

### Approach B: Quickselect (average O(n))

Use quicksort's partition, but recurse into **only the side that contains the answer**. The kth largest sits at index `n - k` in sorted order.

```java
public static int quickSelect(int[] input, int k) {
    int[] a = input.clone();
    int target = a.length - k;                 // index in ascending order
    int lo = 0, hi = a.length - 1;
    while (true) {
        int p = partition(a, lo, hi);          // random-pivot partition from Q21
        if (p == target) return a[p];
        if (p < target) lo = p + 1; else hi = p - 1;
    }
}
```

### Comparison

| Approach | Time | Space | Best when |
|---|---|---|---|
| Sort, then `a[n - k]` | O(n log n) | O(1) to O(n) | Simple, small input |
| Min-heap of size k | O(n log k) | O(k) | k is small, or data is a **stream** (Q58) |
| Quickselect | O(n) average, O(n²) worst | O(1) | One-off query on an array in memory |

## Q26. Search for a target in a rotated sorted array of distinct values in `O(log n)` time.

### Understand the problem

A sorted array `[0, 1, 2, 4, 5, 6, 7]` rotated at some point becomes `[4, 5, 6, 7, 0, 1, 2]`. Find the index of the target (or -1).

### Key insight

When you cut a rotated array at `mid`, **at least one half is normally sorted**. Check whether the target lies inside the sorted half's range. If yes, search there; otherwise, search the other half.

### Steps

1. `lo = 0`, `hi = n - 1`.
2. `mid = lo + (hi - lo) / 2`. If `a[mid]` is the target, return `mid`.
3. If `a[lo] <= a[mid]`, the **left half is sorted**:
4. ... if `a[lo] <= target < a[mid]`, set `hi = mid - 1`; otherwise `lo = mid + 1`.
5. Otherwise the **right half is sorted**:
6. ... if `a[mid] < target <= a[hi]`, set `lo = mid + 1`; otherwise `hi = mid - 1`.
7. Repeat until `lo > hi`, then return -1.

### Picture

```text
a = [4, 5, 6, 7, 0, 1, 2], target = 0

lo=0 hi=6 mid=3   a[mid]=7
[4, 5, 6, 7 | 0, 1, 2]
 sorted left: 4..7. Is 0 in [4, 7)? No -> go right, lo=4

lo=4 hi=6 mid=5   a[mid]=1
[0, 1 | 2]
 a[lo]=0 <= a[mid]=1 -> left sorted: 0..1. Is 0 in [0, 1)? Yes -> hi=4

lo=4 hi=4 mid=4   a[mid]=0 -> found at index 4
```

### Solution

```java
public static int searchRotated(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                         // left half sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                       // right half sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

### Edge cases

- Not rotated at all: the left half is always sorted, and it behaves like normal binary search.
- One element, or an empty array (returns -1).
- `a[lo] <= a[mid]` must use `<=`: when `lo == mid`, the "left half" is one element.
- **With duplicates** (`[1, 1, 1, 3, 1]`), you cannot tell which half is sorted when `a[lo] == a[mid] == a[hi]`. Then shrink both ends by one; the worst case becomes O(n). That is why the question says "distinct".

### Complexity

- **Time:** O(log n): half of the range is discarded each step.
- **Space:** O(1).

## Q27. Find the first non-repeating number in a list containing one million integers.

### Understand the problem

`[4, 5, 1, 2, 0, 4, 1, 2]` → **5** (first number that appears exactly once).

One million integers fits easily in memory (4 MB as `int[]`), so the focus is a clean **O(n)** algorithm. A lead should also cover the follow-ups: memory size of the map, and what to do with a stream.

### Approach: count, then scan in order

1. Pass 1: count each number in a `HashMap<Integer, Integer>`.
2. Pass 2: walk the list in its original order and return the first number with count 1.

### Picture

```text
[4, 5, 1, 2, 0, 4, 1, 2]

counts: 4->2  5->1  1->2  2->2  0->1

scan:  4 (2) no
       5 (1) YES -> 5
```

### Solution

```java
public static OptionalInt firstNonRepeating(int[] a) {
    Map<Integer, Integer> count = new HashMap<>(a.length * 2);    // pre-size: no rehashing
    for (int x : a) {
        count.merge(x, 1, Integer::sum);
    }
    for (int x : a) {
        if (count.get(x) == 1) {
            return OptionalInt.of(x);
        }
    }
    return OptionalInt.empty();
}
```

### Memory and performance thinking (what a lead should add)

- A `HashMap<Integer, Integer>` with 1 million distinct keys costs roughly **50-80 MB** (boxed `Integer` objects and map entries). Fine for one call, heavy if it runs per request.
- **If values are in a known small range** (say 0-1,000,000): use an `int[]` or `byte[]` counter (count 0, 1, "2 or more"). That is 1 MB and very fast.
- A primitive-collection library (Eclipse Collections, fastutil `Int2IntOpenHashMap`) avoids boxing and cuts memory by about 3-5x.

### Follow-up: numbers arrive as a stream, answer at any moment

Keep counts plus a **queue of candidates** in arrival order. When asked, remove from the front while the front's count is above 1.

```java
class FirstUnique {
    private final Map<Integer, Integer> count = new HashMap<>();
    private final Deque<Integer> queue = new ArrayDeque<>();

    void add(int x) {
        if (count.merge(x, 1, Integer::sum) == 1) {
            queue.addLast(x);                // new number, may be the answer
        }
    }

    OptionalInt first() {
        while (!queue.isEmpty() && count.get(queue.peekFirst()) > 1) {
            queue.pollFirst();               // lazily drop numbers that repeated
        }
        return queue.isEmpty() ? OptionalInt.empty() : OptionalInt.of(queue.peekFirst());
    }
}
```

Each number enters and leaves the queue at most once, so the total cost is O(n) and each query is O(1) amortised.

### Complexity

- **Time:** O(n).
- **Space:** O(k) for k distinct values.

## Q28. Find the longest common prefix among a group of strings.

### Understand the problem

`["flower", "flow", "flight"]` → `"fl"`. `["dog", "car"]` → `""`.

### Approach: vertical scanning

1. Take the first string as a reference.
2. For each position `i` in it, check the character at `i` in **every** other string.
3. Stop at the first position where a string is too short or has a different character.
4. The prefix is the reference string up to that position.

### Picture

```text
         i: 0 1 2 3
flower      f l o w ...
flow        f l o w
flight      f l i g ...

i=0: f f f  all same
i=1: l l l  all same
i=2: o o i  mismatch -> stop

Prefix = "fl"
```

### Solution

```java
public static String longestCommonPrefix(String[] words) {
    if (words == null || words.length == 0) return "";
    String first = words[0];
    for (int i = 0; i < first.length(); i++) {
        char c = first.charAt(i);
        for (int w = 1; w < words.length; w++) {
            if (i >= words[w].length() || words[w].charAt(i) != c) {
                return first.substring(0, i);
            }
        }
    }
    return first;
}
```

### Other approaches

| Approach | Idea | Time |
|---|---|---|
| Vertical scanning (above) | Column by column, stops early | O(S), S = total characters |
| Sort, then compare first and last | After sorting, the first and last strings differ the most | O(n log n · m) |
| Binary search on length | Test if a prefix of length L is shared | O(S log m) |
| Trie | Walk down while each node has one child | O(S), useful for many queries (Q70) |

### Edge cases

- Empty array → `""`. One string → that string.
- An empty string in the list → `""`.

### Complexity

- **Time:** O(S) in the worst case, where S is the total number of characters. It is often much less because it stops at the first mismatch.
- **Space:** O(1) apart from the result.

## Q29. Find the longest substring without repeating characters.

### Understand the problem

- `"abcabcbb"` → `"abc"`, length 3.
- `"pwwkew"` → `"wke"`, length 3. (`"pwke"` is a subsequence, not a substring.)

### Approach: sliding window with "last seen" positions

A **window** `[left, right]` always contains unique characters.

1. Move `right` one character at a time.
2. Keep a map of each character's **last index**.
3. If the new character was seen **inside** the current window, jump `left` to just after that earlier position.
4. Update the character's last index and the best length.

### Picture

```text
"abcabcbb"     window = [L..R]

R=0 'a'  window "a"        best 1     last: a0
R=1 'b'  window "ab"       best 2     last: b1
R=2 'c'  window "abc"      best 3     last: c2
R=3 'a'  a seen at 0 (inside window) -> L = 1
         window "bca"      best 3     last: a3
R=4 'b'  b seen at 1 (inside) -> L = 2
         window "cab"      best 3
R=5 'c'  c seen at 2 (inside) -> L = 3
         window "abc"      best 3
R=6 'b'  b seen at 4 (inside) -> L = 5
         window "cb"
R=7 'b'  b seen at 6 (inside) -> L = 7
         window "b"

Answer: 3
```

### Solution

```java
public static int lengthOfLongestUnique(String s) {
    Map<Character, Integer> lastSeen = new HashMap<>();
    int best = 0;
    int left = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        Integer prev = lastSeen.get(c);
        if (prev != null && prev >= left) {    // only repeats INSIDE the window matter
            left = prev + 1;
        }
        lastSeen.put(c, right);
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Why `prev >= left`?** In `"abba"`, at the last `a` the old `a` (index 0) is **outside** the window (left is already 2). Without the check, `left` would jump **backwards** to 1 and the answer would be wrong.

For ASCII input, replace the map with `int[128]` filled with -1. It is faster.

To return the substring itself, remember `bestStart` whenever `best` improves, then return `s.substring(bestStart, bestStart + best)`.

### Complexity

- **Time:** O(n). `right` moves n times and `left` only moves forward.
- **Space:** O(k) for distinct characters.

## Q30. Find the longest substring containing at most `k` distinct characters.

### Understand the problem

`"eceba"`, k = 2 → `"ece"`, length 3.

### Approach: sliding window with a count map

1. Grow the window by moving `right` and add the character to a count map.
2. While the map has **more than k** keys, shrink from the left: decrease the count of `s[left]`, remove it from the map at 0, and move `left` forward.
3. The window is now valid; update the best length.

### Picture

```text
"eceba", k = 2

R=0 e  {e:1}            window "e"     best 1
R=1 c  {e:1,c:1}        window "ec"    best 2
R=2 e  {e:2,c:1}        window "ece"   best 3
R=3 b  {e:2,c:1,b:1}    3 distinct > 2 -> shrink
       remove s[0]=e    {e:1,c:1,b:1}  still 3
       remove s[1]=c    {e:1,b:1}      ok, L=2
                        window "eb"
R=4 a  {e:1,b:1,a:1}    shrink
       remove s[2]=e    {b:1,a:1}      L=3
                        window "ba"

Answer: 3 ("ece")
```

### Solution

```java
public static int longestWithKDistinct(String s, int k) {
    if (k <= 0) return 0;
    Map<Character, Integer> count = new HashMap<>();
    int best = 0;
    int left = 0;
    for (int right = 0; right < s.length(); right++) {
        count.merge(s.charAt(right), 1, Integer::sum);
        while (count.size() > k) {
            char out = s.charAt(left++);
            if (count.merge(out, -1, Integer::sum) == 0) {
                count.remove(out);
            }
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

### The sliding-window template (reuse it)

```text
for right in 0..n-1:
    add a[right] to the window state
    while the window is invalid:
        remove a[left] from the state, left++
    update the answer with the window [left, right]
```

Q29, Q30, Q73 and Q74 all follow this shape. Only "window state" and "invalid" change.

### Complexity

- **Time:** O(n). Each character enters and leaves the window once.
- **Space:** O(k).

## Q31. Find the maximum sum of any contiguous window of size `k`.

### Understand the problem

`[2, 1, 5, 1, 3, 2]`, k = 3 → windows `[2,1,5]=8`, `[1,5,1]=7`, `[5,1,3]=9`, `[1,3,2]=6`. Answer: **9**.

### Approach: fixed sliding window

Do not re-add k numbers for every window. When the window slides one step, **add the new element and subtract the one that left**.

1. Sum the first k elements.
2. For each next element: `sum = sum + a[i] - a[i - k]`.
3. Track the maximum.

### Picture

```text
[2, 1, 5, 1, 3, 2], k = 3

[2  1  5] 1  3  2     sum = 8         max 8
 2 [1  5  1] 3  2     8 + 1 - 2 = 7   max 8
 2  1 [5  1  3] 2     7 + 3 - 1 = 9   max 9
 2  1  5 [1  3  2]    9 + 2 - 5 = 6   max 9
```

### Solution

```java
public static long maxWindowSum(int[] a, int k) {
    if (k <= 0 || k > a.length) throw new IllegalArgumentException("bad k: " + k);
    long sum = 0;
    for (int i = 0; i < k; i++) sum += a[i];
    long max = sum;
    for (int i = k; i < a.length; i++) {
        sum += a[i] - a[i - k];
        max = Math.max(max, sum);
    }
    return max;
}
```

`long` protects against overflow when many large `int` values are added.

### Complexity

- **Time:** O(n) instead of O(n·k) for recomputing each window.
- **Space:** O(1).

## Q32. Find the maximum sum of any nonempty contiguous subarray.

### Understand the problem

`[-2, 1, -3, 4, -1, 2, 1, -5, 4]` → `[4, -1, 2, 1]`, sum **6**.

### Approach: Kadane's algorithm

At each position, decide: **extend** the previous subarray, or **start fresh** here? If the running sum so far is negative, it only drags the total down, so start fresh.

1. `current` = best sum of a subarray **ending here**.
2. For each element: `current = max(x, current + x)`.
3. `best = max(best, current)`.
4. Start both with the first element (so an all-negative array returns its largest element, not 0).

### Picture

```text
x:        -2   1  -3   4  -1   2   1  -5   4
current:  -2   1  -2   4   3   5   6   1   5
best:     -2   1   1   4   4   5   6   6   6

At x=1:  max(1, -2+1=-1)  -> start fresh at 1
At x=4:  max(4, -2+4=2)   -> start fresh at 4
At x=-1: max(-1, 4-1=3)   -> extend
Answer: 6 (subarray from the 4 to the 1)
```

### Solution (with the subarray's position)

```java
public record MaxSub(long sum, int from, int to) {}

public static MaxSub maxSubarray(int[] a) {
    if (a.length == 0) throw new IllegalArgumentException("empty array");
    long current = a[0], best = a[0];
    int start = 0, bestFrom = 0, bestTo = 0;
    for (int i = 1; i < a.length; i++) {
        if (current < 0) {           // the sum so far hurts: start a new subarray at i
            current = a[i];
            start = i;
        } else {
            current += a[i];
        }
        if (current > best) {
            best = current;
            bestFrom = start;
            bestTo = i;
        }
    }
    return new MaxSub(best, bestFrom, bestTo);
}
```

### Edge cases

- **All negative** `[-3, -1, -2]` → -1. The problem says **nonempty**, so 0 (an empty subarray) is not allowed. Starting `best` at 0 is a common bug.
- One element → that element.

### Complexity

- **Time:** O(n).
- **Space:** O(1).

Brute force tries every start and end: O(n²) with running sums, O(n³) without.

## Q33. Find the longest subarray whose sum equals `k`, allowing both positive and negative numbers.

### Why a sliding window does not work here

With negative numbers, growing the window can make the sum go **down**, so we cannot decide when to shrink. We need **prefix sums**.

### Key idea

`prefix[i]` = sum of elements from index 0 to i. The sum of the subarray `(j, i]` = `prefix[i] - prefix[j]`.

We want `prefix[i] - prefix[j] = k`, so we look for an earlier `prefix[j] = prefix[i] - k`. For the **longest** subarray, we want the **earliest** such j.

### Steps

1. Keep a map: prefix sum → **first** index where it appeared. Put `0 → -1` in it (the empty prefix before index 0).
2. Walk through the array and keep a running sum.
3. If `sum - k` is in the map, a subarray ending at i has sum k. Its length is `i - map.get(sum - k)`.
4. Add `sum` to the map **only if it is not already there** (keep the earliest index).

### Picture

```text
a = [1, -1, 5, -2, 3],  k = 3

i   a[i]  sum   need sum-k   found at   length
-          0                            map {0:-1}
0    1     1      -2          -
1   -1     0      -3          -         (0 already in map, keep -1)
2    5     5       2          -         map {0:-1, 1:0, 5:2}
3   -2     3       0         -1        3 - (-1) = 4   [1,-1,5,-2]  map adds 3:3
4    3     6       3          3         4 - 3 = 1      [3]  (shorter)

Answer: 4
```

### Solution

```java
public static int longestSubarrayWithSum(int[] a, long k) {
    Map<Long, Integer> firstIndex = new HashMap<>();
    firstIndex.put(0L, -1);
    long sum = 0;
    int best = 0;
    for (int i = 0; i < a.length; i++) {
        sum += a[i];
        Integer j = firstIndex.get(sum - k);
        if (j != null) {
            best = Math.max(best, i - j);
        }
        firstIndex.putIfAbsent(sum, i);      // keep the EARLIEST index for each sum
    }
    return best;
}
```

### Related variants

- **Count** subarrays with sum k: map prefix sum → **how many times** it appeared, and add that count each time.
- **Only positive numbers:** a sliding window works and needs O(1) space.

### Complexity

- **Time:** O(n).
- **Space:** O(n) for the map.

## Q34. Given daily stock prices, find the maximum profit from one purchase followed by one sale.

### Understand the problem

`[7, 1, 5, 3, 6, 4]` → buy at 1, sell at 6, profit **5**. You must buy before you sell. If prices only fall, the profit is 0 (do not trade).

### Approach: track the cheapest price so far

1. Keep `minPrice` = lowest price seen so far.
2. For each day, the best sale today is `price - minPrice`.
3. Track the best profit, then update `minPrice`.

### Picture

```text
day:     0  1  2  3  4  5
price:   7  1  5  3  6  4
minSoFar 7  1  1  1  1  1
profit   0  0  4  2  5  3
best     0  0  4  4  5  5

Answer: 5 (buy day 1 at 1, sell day 4 at 6)
```

### Solution

```java
public static int maxProfit(int[] prices) {
    int minPrice = Integer.MAX_VALUE;
    int best = 0;
    for (int p : prices) {
        if (p < minPrice) {
            minPrice = p;
        } else {
            best = Math.max(best, p - minPrice);
        }
    }
    return best;
}
```

### Follow-ups interviewers like

| Variant | Idea |
|---|---|
| Unlimited buy/sell (one share at a time) | Add every rise: `profit += max(0, p[i] - p[i-1])` |
| At most 2 transactions | Track 4 states: buy1, sell1, buy2, sell2 |
| Cooldown day or a fee per trade | DP with "holding" and "not holding" states |
| Return the days, not only the profit | Remember the index of `minPrice` when `best` improves |

### Complexity

- **Time:** O(n).
- **Space:** O(1).

## Q35. Merge overlapping intervals and calculate their total covered duration without double-counting overlaps.

### Understand the problem

`[[1,3], [2,6], [8,10], [15,18]]` → merged `[[1,6], [8,10], [15,18]]`. Total covered = 5 + 2 + 3 = **10**.

Ask: are the ends inclusive? Do `[1,4]` and `[4,5]` overlap (touching)? Here, touching intervals **are merged**. For durations (meetings, outages), you usually treat intervals as `[start, end)`, so touching does not add time either way.

### Approach

1. Sort intervals by start.
2. Start a "current" interval with the first one.
3. For each next interval: if it starts **at or before** the current end, they overlap, so extend the current end to `max(end, next.end)`.
4. Otherwise, save the current interval and start a new one.
5. Total duration = the sum of `(end - start)` over the merged intervals.

### Picture

```text
sorted: [1,3] [2,6] [8,10] [15,18]

time     0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16 17 18
[1,3]       [=====]
[2,6]          [===========]
[8,10]                           [=====]
[15,18]                                               [========]
merged      [==============]     [=====]              [========]

[2,6] starts at 2 <= current end 3  -> merge into [1,6]
[8,10] starts at 8 > 6               -> save [1,6], start [8,10]
[15,18] starts at 15 > 10            -> save [8,10], start [15,18]

Merged: [1,6] [8,10] [15,18]
Total:   5   +  2   +  3   = 10
```

### Solution

```java
public record Interval(long start, long end) {
    public long length() { return end - start; }
}

public static List<Interval> merge(List<Interval> input) {
    if (input.isEmpty()) return List.of();
    List<Interval> sorted = new ArrayList<>(input);
    sorted.sort(Comparator.comparingLong(Interval::start));
    List<Interval> merged = new ArrayList<>();
    long start = sorted.get(0).start();
    long end = sorted.get(0).end();
    for (Interval next : sorted.subList(1, sorted.size())) {
        if (next.start() <= end) {                  // overlap or touch
            end = Math.max(end, next.end());        // [1,10] then [2,3]: keep 10
        } else {
            merged.add(new Interval(start, end));
            start = next.start();
            end = next.end();
        }
    }
    merged.add(new Interval(start, end));
    return merged;
}

public static long totalCovered(List<Interval> input) {
    return merge(input).stream().mapToLong(Interval::length).sum();
}
```

**Common bug:** writing `end = next.end()` instead of `Math.max(end, next.end())`. For `[1,10]` and `[2,3]`, the merged end must stay 10.

### Complexity

- **Time:** O(n log n) for sorting. The merge itself is O(n).
- **Space:** O(n) for the sorted copy and the output.

**Real-world uses:** total downtime from overlapping incident windows, total billable hours, free time between meetings (the gaps between merged intervals).

## Q36. Determine whether an expression containing brackets is balanced.

### Understand the problem

- `"{[()]}"` → balanced. `"([)]"` → not balanced (wrong nesting). `"(("` → not balanced.
- Other characters (`"a + (b * c)"`) are ignored.

### Approach: a stack

1. Walk through the characters.
2. On an opening bracket, push the **closing bracket we expect** onto the stack.
3. On a closing bracket: if the stack is empty, or the top is not this bracket, return `false`. Otherwise pop.
4. At the end, the stack must be empty.

### Picture

```text
"{[()]}"

char   action            stack (top on the right)
{      push }            }
[      push ]            } ]
(      push )            } ] )
)      top ) matches     } ]
]      top ] matches     }
}      top } matches     (empty)  -> balanced

"([)]"
(      push )            )
[      push ]            ) ]
)      top is ], not )   -> NOT balanced
```

### Solution

```java
public static boolean isBalanced(String s) {
    Deque<Character> stack = new ArrayDeque<>();     // not the old synchronized Stack class
    for (char c : s.toCharArray()) {
        switch (c) {
            case '(' -> stack.push(')');
            case '[' -> stack.push(']');
            case '{' -> stack.push('}');
            case ')', ']', '}' -> {
                if (stack.isEmpty() || stack.pop() != c) {
                    return false;
                }
            }
            default -> { }                         // ignore other characters
        }
    }
    return stack.isEmpty();
}
```

### Edge cases

- Empty string → balanced.
- Only closing `")"` → the empty-stack check catches it.
- Only opening `"(("` → the final `isEmpty()` check catches it.
- With only one bracket type, a simple counter works (never below 0, ends at 0). With several types, you need the stack to check the order.

### Complexity

- **Time:** O(n).
- **Space:** O(n) in the worst case (all opening brackets).

## Linked-list node used in Q37-Q41

```java
public class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}
```

**Dummy (sentinel) node trick:** many linked-list problems change the head. Create `ListNode dummy = new ListNode(0)` before the head, work on `dummy.next`, and return `dummy.next` at the end. It removes most "is this the head?" special cases.

## Q37. Reverse a singly linked list.

### Understand the problem

`1 → 2 → 3 → 4 → null` becomes `4 → 3 → 2 → 1 → null`.

### Approach: three pointers (iterative)

1. `prev = null`, `curr = head`.
2. While `curr` is not null:
3. ... save `next = curr.next` (so we do not lose the rest of the list),
4. ... point `curr.next` back to `prev`,
5. ... move `prev` to `curr` and `curr` to `next`.
6. When `curr` is null, `prev` is the new head.

### Picture

```text
Start:   null    1 -> 2 -> 3 -> null
         prev   curr

Step 1:  null <- 1    2 -> 3 -> null       1.next = null
                prev curr

Step 2:  null <- 1 <- 2    3 -> null       2.next = 1
                     prev curr

Step 3:  null <- 1 <- 2 <- 3    null       3.next = 2
                          prev  curr

curr is null -> return prev (3):   3 -> 2 -> 1 -> null
```

### Solution

```java
public static ListNode reverse(ListNode head) {
    ListNode prev = null;
    ListNode curr = head;
    while (curr != null) {
        ListNode next = curr.next;   // 1. remember the rest
        curr.next = prev;            // 2. turn the arrow around
        prev = curr;                 // 3. step forward
        curr = next;
    }
    return prev;
}
```

### Recursive version

```java
public static ListNode reverseRecursive(ListNode head) {
    if (head == null || head.next == null) return head;
    ListNode newHead = reverseRecursive(head.next);   // reverse the rest
    head.next.next = head;                            // the next node points back to me
    head.next = null;
    return newHead;
}
```

Mention the risk: recursion uses O(n) stack, and a list of 100,000 nodes can cause `StackOverflowError`. Prefer the loop in production.

### Complexity

- **Time:** O(n).
- **Space:** O(1) iterative, O(n) recursive.

## Q38. Swap adjacent linked-list nodes in pairs: `1 → 2 → 3 → 4 → 5` becomes `2 → 1 → 4 → 3 → 5`.

### Understand the problem

Swap the **nodes**, not only their values (interviewers usually say so). An odd last node stays where it is.

### Approach: dummy node + rewire three links per pair

1. Create `dummy → head`. Let `prev = dummy`.
2. While there are two nodes after `prev` (call them `first` and `second`):
3. ... `first.next = second.next` (first points past the pair),
4. ... `second.next = first` (second points to first),
5. ... `prev.next = second` (the node before the pair points to second),
6. ... move `prev` to `first` (now the last node of the swapped pair).
7. Return `dummy.next`.

### Picture

```text
dummy -> 1 -> 2 -> 3 -> 4 -> 5
 prev   first second

Rewire:
  first.next  = 3       1 -> 3
  second.next = first   2 -> 1
  prev.next   = second  dummy -> 2

dummy -> 2 -> 1 -> 3 -> 4 -> 5
              prev first second

Rewire the pair (3, 4):
dummy -> 2 -> 1 -> 4 -> 3 -> 5
                        prev  (only 5 left, no pair) -> stop

Result: 2 -> 1 -> 4 -> 3 -> 5
```

### Solution

```java
public static ListNode swapPairs(ListNode head) {
    ListNode dummy = new ListNode(0, head);
    ListNode prev = dummy;
    while (prev.next != null && prev.next.next != null) {
        ListNode first = prev.next;
        ListNode second = first.next;

        first.next = second.next;
        second.next = first;
        prev.next = second;

        prev = first;
    }
    return dummy.next;
}
```

### Edge cases

- Empty list or one node: returned unchanged.
- Even length: every node is swapped. Odd length: the last node stays.

### Complexity

- **Time:** O(n).
- **Space:** O(1).

**Follow-up:** "Reverse in groups of k." Count k nodes ahead; if there are k, reverse that group with the Q37 loop and connect it to the previous group; leave a final group shorter than k as it is.

## Q39. Merge two sorted linked lists.

### Understand the problem

`1 → 3 → 5` and `2 → 4 → 6` → `1 → 2 → 3 → 4 → 5 → 6`. Reuse the existing nodes (no copies).

### Approach: dummy node + tail pointer

1. `dummy` is a placeholder head; `tail` is the last node of the merged list.
2. While both lists have nodes: attach the smaller head to `tail`, move that list forward, move `tail` forward.
3. Attach whatever is left of the other list (it is already sorted).
4. Return `dummy.next`.

### Picture

```text
l1: 1 -> 3 -> 5
l2: 2 -> 4 -> 6

dummy                       compare 1 vs 2 -> take 1
dummy -> 1                  compare 3 vs 2 -> take 2
dummy -> 1 -> 2             compare 3 vs 4 -> take 3
dummy -> 1 -> 2 -> 3        compare 5 vs 4 -> take 4
dummy -> 1 -> 2 -> 3 -> 4   compare 5 vs 6 -> take 5
dummy -> 1 -> 2 -> 3 -> 4 -> 5
l1 empty -> attach rest of l2 (6)
Result: 1 -> 2 -> 3 -> 4 -> 5 -> 6
```

### Solution

```java
public static ListNode mergeTwo(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {          // <= keeps equal values in l1-first order (stable)
            tail.next = l1;
            l1 = l1.next;
        } else {
            tail.next = l2;
            l2 = l2.next;
        }
        tail = tail.next;
    }
    tail.next = (l1 != null) ? l1 : l2;  // attach the remainder in one step
    return dummy.next;
}
```

### Complexity

- **Time:** O(n + m).
- **Space:** O(1): only pointers change.

This is the building block for merge sort on a linked list and for merging k lists (Q60).

## Q40. Detect a cycle in a linked list and return the node where the cycle begins.

### Understand the problem

```text
3 -> 2 -> 0 -> -4
     ^          |
     +----------+       the cycle starts at node 2
```

Return the node `2`, or `null` if there is no cycle.

### Approach: Floyd's tortoise and hare

**Phase 1: is there a cycle?**

1. `slow` moves 1 step, `fast` moves 2 steps.
2. If `fast` reaches null, there is no cycle.
3. If they meet, there is a cycle.

**Phase 2: where does it start?**

1. Put one pointer back at `head`; keep the other at the meeting point.
2. Move **both one step at a time**. The node where they meet is the start of the cycle.

### Why phase 2 works

```text
head ----- a steps ----> START ---- b steps ----> MEET
                           ^                        |
                           +------ c steps ---------+
cycle length L = b + c

When they meet: slow walked a + b, fast walked a + b + kL (k extra laps).
fast walks twice as far:  2(a + b) = a + b + kL   ->   a = kL - b = (k-1)L + c

So walking a steps from head lands on START, and walking a steps from MEET
(c steps, plus full laps) also lands on START. They arrive together.
```

### Picture with the example

```text
nodes: 3(0) -> 2(1) -> 0(2) -> -4(3) -> back to 2(1)

step  slow  fast
0     3     3
1     2     0
2     0     2       (fast: 0 -> -4 -> 2)
3     -4    -4      meet at -4

Phase 2: p1 = head(3), p2 = -4
step 1: p1 = 2, p2 = 2  -> meet -> cycle starts at node 2
```

### Solution

```java
public static ListNode detectCycleStart(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {                       // phase 1: cycle found
            ListNode p = head;
            while (p != slow) {                   // phase 2: find the entry
                p = p.next;
                slow = slow.next;
            }
            return p;
        }
    }
    return null;                                  // fast hit the end: no cycle
}
```

### Alternative

Store visited nodes in a `Set<ListNode>` (identity-based because `ListNode` does not override `equals`). The first node seen twice is the start. That is O(n) space, while Floyd needs O(1).

### Complexity

- **Time:** O(n).
- **Space:** O(1).

**Real use:** detecting loops in "next pointer" chains, such as a corrupted chain of approvals or redirects. The same idea finds the duplicate in an array of n + 1 values in the range 1..n.

## Q41. Partition a linked list into nodes containing odd and even values while preserving order within each group.

### Understand the problem

`1 → 4 → 3 → 2 → 5 → 6` → odd values first, then even values, each group in original order: `1 → 3 → 5 → 4 → 2 → 6`.

Ask: odd **values** or odd **positions**? This question says values. Which group goes first? Here odd first; it is easy to flip.

### Approach: two separate chains, then join

1. Make two dummy heads: `oddDummy` and `evenDummy`, with tails `oddTail` and `evenTail`.
2. Walk the list. Attach each node to the end of the odd or even chain.
3. Set `evenTail.next = null` (**important**: otherwise the last even node may still point into the old list and create a cycle).
4. Join: `oddTail.next = evenDummy.next`.
5. Return `oddDummy.next`.

### Picture

```text
input: 1 -> 4 -> 3 -> 2 -> 5 -> 6

node   odd chain          even chain
1      1
4      1                  4
3      1 -> 3             4
2      1 -> 3             4 -> 2
5      1 -> 3 -> 5        4 -> 2
6      1 -> 3 -> 5        4 -> 2 -> 6

join:  1 -> 3 -> 5 -> 4 -> 2 -> 6 -> null
```

### Solution

```java
public static ListNode oddEvenByValue(ListNode head) {
    ListNode oddDummy = new ListNode(0), evenDummy = new ListNode(0);
    ListNode oddTail = oddDummy, evenTail = evenDummy;
    for (ListNode n = head; n != null; n = n.next) {
        if (n.val % 2 != 0) {               // != 0 also works for negative odd values
            oddTail.next = n;
            oddTail = n;
        } else {
            evenTail.next = n;
            evenTail = n;
        }
    }
    evenTail.next = null;                   // cut the old link: prevents a cycle
    oddTail.next = evenDummy.next;
    return oddDummy.next;
}
```

### Edge cases

- All odd or all even: one chain is empty, and the join still works because the dummy's `next` is `null`.
- Empty list: returns `null`.
- Forgetting `evenTail.next = null`: for `1 → 2 → 3`, node 2 would still point to 3, giving `1 → 3 → 2 → 3 → 2 ...`, an infinite loop.

### Complexity

- **Time:** O(n).
- **Space:** O(1): nodes are re-linked, not copied.

## Binary-tree node used in Q42, Q43, Q64, Q65

```java
public class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}
```

## Q42. Perform level-order traversal of a binary tree.

### Understand the problem

```text
        3
       / \
      9   20
         /  \
        15   7

Level order: [[3], [9, 20], [15, 7]]
```

### Approach: BFS with a queue, one level at a time

1. Put the root in a queue.
2. While the queue is not empty:
3. ... read `size = queue.size()`: that many nodes form the **current level**,
4. ... remove `size` nodes, record their values, and add their children to the queue,
5. ... save the level's list.

### Picture

```text
queue (front on the left)          level output
[3]                    size 1  ->  [3]          add 9, 20
[9, 20]                size 2  ->  [9, 20]      add 15, 7 (9 has no children)
[15, 7]                size 2  ->  [15, 7]      no children
[]                     done
```

### Solution

```java
public static List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> levels = new ArrayList<>();
    if (root == null) return levels;
    Deque<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size();                 // freeze the size of this level
        List<Integer> level = new ArrayList<>(size);
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        levels.add(level);
    }
    return levels;
}
```

`ArrayDeque` does not accept `null`, so check children before adding them.

### Variants (same skeleton)

| Variant | Change |
|---|---|
| Zigzag order | Reverse every other level (or add to the front of a `LinkedList`) |
| Right side view | Take the **last** node of each level |
| Level averages or maximums | Aggregate inside the `for` loop |
| Minimum depth | Return the level number when you meet the first leaf |

### Complexity

- **Time:** O(n).
- **Space:** O(w), where w is the widest level (up to n/2 in a full tree).

## Q43. Find the lowest common ancestor of two nodes in a binary tree.

### Understand the problem

The **lowest common ancestor (LCA)** of `p` and `q` is the deepest node that has both of them in its subtree. A node can be an ancestor of itself.

```text
            3
          /   \
         5     1
        / \   / \
       6   2 0   8
          / \
         7   4

LCA(5, 1) = 3      LCA(5, 4) = 5      LCA(7, 4) = 2
```

Ask: is it a **binary search tree** (then use values to steer left or right)? Are both nodes guaranteed to exist? Here: a plain binary tree, both nodes exist.

### Approach: one post-order DFS

Ask each subtree: "Did you find `p` or `q`?"

1. If the node is `null`, return `null`.
2. If the node is `p` or `q`, return the node itself.
3. Search the left and right subtrees.
4. If **both** sides return something, `p` and `q` are on different sides, so this node is the LCA.
5. Otherwise return whichever side is not `null` (it carries the found node or the LCA upward).

### Picture: LCA(7, 4)

```text
            3          left=2 (from 5), right=null -> return 2
          /   \
         5     1       5: left (6)=null, right (2)=2 -> return 2
        / \            1: finds nothing -> null
       6   2           2: left=7, right=4 -> BOTH found -> return 2 (the LCA)
          / \
         7   4         7 is p -> return 7;  4 is q -> return 4

Answer bubbles up: 2
```

### Solution

```java
public static TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) {
        return root;
    }
    TreeNode left = lca(root.left, p, q);
    TreeNode right = lca(root.right, p, q);
    if (left != null && right != null) {
        return root;                    // p and q are on different sides
    }
    return (left != null) ? left : right;
}
```

### If the tree is a BST

Use the ordering: if both values are smaller than the node, go left; if both are larger, go right; otherwise this node is where they split, so it is the LCA. O(h) time, O(1) space with a loop.

```java
while (root != null) {
    if (p.val < root.val && q.val < root.val) root = root.left;
    else if (p.val > root.val && q.val > root.val) root = root.right;
    else return root;
}
```

### If a node might be missing

The simple version returns `p` when only `p` exists, which is wrong. Count how many of the two you actually found (a second pass, or return a small result object with a found-count) and return `null` unless both were found.

### Complexity

- **Time:** O(n).
- **Space:** O(h) recursion stack, where h is the tree height (O(log n) when balanced, O(n) when skewed).

## Q44. Rotate an `n × n` matrix by 90 degrees in place.

### Understand the problem

Clockwise rotation:

```text
1 2 3        7 4 1
4 5 6   ->   8 5 2
7 8 9        9 6 3
```

### Approach: transpose, then reverse each row

1. **Transpose:** swap `m[i][j]` with `m[j][i]` for all `j > i` (mirror across the main diagonal).
2. **Reverse each row.**

For counter-clockwise: transpose, then reverse each **column** (or reverse rows first, then transpose).

### Picture

```text
Original      Transpose       Reverse each row
1 2 3         1 4 7           7 4 1
4 5 6   ->    2 5 8    ->     8 5 2
7 8 9         3 6 9           9 6 3

Transpose swaps across the diagonal (1, 5, 9 stay):
  (0,1)<->(1,0): 2<->4    (0,2)<->(2,0): 3<->7    (1,2)<->(2,1): 6<->8
```

### Solution

```java
public static void rotateClockwise(int[][] m) {
    int n = m.length;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {        // j > i: each pair swapped once
            int t = m[i][j];
            m[i][j] = m[j][i];
            m[j][i] = t;
        }
    }
    for (int[] row : m) {
        for (int l = 0, r = n - 1; l < r; l++, r--) {
            int t = row[l];
            row[l] = row[r];
            row[r] = t;
        }
    }
}
```

**Alternative: rotate four cells at a time, ring by ring.** For each layer, move `top → right → bottom → left → top`. Same O(n²), a single pass, but harder to get right on a whiteboard.

### Edge cases

- `n = 0` or `n = 1`: nothing changes.
- **Not square** (`m × n`): in-place rotation is impossible because the shape changes to `n × m`. Create a new matrix: `result[j][m - 1 - i] = a[i][j]`.

### Complexity

- **Time:** O(n²). Every cell moves.
- **Space:** O(1).

## Q45. Traverse a matrix in spiral order.

### Understand the problem

```text
1  2  3  4
5  6  7  8        ->  1 2 3 4 8 12 11 10 9 5 6 7
9 10 11 12
```

### Approach: four shrinking boundaries

Keep `top`, `bottom`, `left`, `right`. Walk one side, then move that boundary inward.

1. Go **right** along `top`, then `top++`.
2. Go **down** along `right`, then `right--`.
3. If rows remain (`top <= bottom`), go **left** along `bottom`, then `bottom--`.
4. If columns remain (`left <= right`), go **up** along `left`, then `left++`.
5. Repeat while `top <= bottom` and `left <= right`.

The checks in steps 3 and 4 stop a single remaining row or column from being read twice.

### Picture

```text
top=0 bottom=2 left=0 right=3

 1 →  2 →  3 →  4      pass 1: right along row 0: 1 2 3 4     top = 1
                ↓
 5    6 →  7     8      pass 2: down column 3: 8 12        right = 2
 ↑               ↓
 9 ← 10 ← 11 ← 12      pass 3: left along row 2: 11 10 9   bottom = 1
                        pass 4: up column 0: 5              left = 1

Round 2 (inner part): right along row 1: 6 7, then top = 2 > bottom = 1 -> stop

Output: 1 2 3 4 8 12 11 10 9 5 6 7
```

### Solution

```java
public static List<Integer> spiral(int[][] m) {
    List<Integer> out = new ArrayList<>();
    if (m.length == 0) return out;
    int top = 0, bottom = m.length - 1, left = 0, right = m[0].length - 1;
    while (top <= bottom && left <= right) {
        for (int c = left; c <= right; c++) out.add(m[top][c]);
        top++;
        for (int r = top; r <= bottom; r++) out.add(m[r][right]);
        right--;
        if (top <= bottom) {
            for (int c = right; c >= left; c--) out.add(m[bottom][c]);
            bottom--;
        }
        if (left <= right) {
            for (int r = bottom; r >= top; r--) out.add(m[r][left]);
            left++;
        }
    }
    return out;
}
```

### Edge cases

- One row `[[1, 2, 3]]` → `1 2 3` (step 3 is skipped by its check).
- One column → top to bottom.
- Empty matrix → empty list.

### Complexity

- **Time:** O(m·n).
- **Space:** O(1) extra, apart from the output.

## Q46. Given a matrix cell and radius `k`, calculate the sum within its surrounding square neighborhood, including diagonals and respecting matrix boundaries.

### Understand the problem

For cell `(r, c)` and radius `k`, sum all cells with rows `r-k..r+k` and columns `c-k..c+k`, clipped to the matrix edges.

```text
matrix (4 x 4)          cell (1,1), k = 1  -> rows 0..2, cols 0..2
 1  2  3  4              1  2  3
 5  6  7  8              5 [6] 7     sum = 1+2+3+5+6+7+9+10+11 = 54
 9 10 11 12              9 10 11
13 14 15 16

cell (0,0), k = 1 -> rows -1..1 clipped to 0..1, cols 0..1 -> 1+2+5+6 = 14
```

### Approach 1: direct loops (one query)

Clip the bounds with `max(0, ...)` and `min(n - 1, ...)` and add everything inside. That is O(k²) per query: fine for one query.

### Approach 2: 2D prefix sums (many queries)

If there are many queries (for example, "blur" every cell of an image), build a **prefix-sum table** once. Then every rectangle sum costs **O(1)**.

`P[i][j]` = sum of all cells in rows `0..i-1` and columns `0..j-1` (one extra row and column of zeros make the edges easy).

1. Build: `P[i+1][j+1] = m[i][j] + P[i][j+1] + P[i+1][j] - P[i][j]`.
2. For a query, clip: `r1 = max(0, r-k)`, `r2 = min(rows-1, r+k)`, and the same for columns.
3. Sum = `P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]`.

### Picture: why the query formula works

```text
Want the sum of rectangle D.

+---------+-------+
|    A    |   B   |      P[r2+1][c2+1] = A + B + C + D
+---------+-------+      P[r1][c2+1]   = A + B
|    C    |   D   |      P[r2+1][c1]   = A + C
+---------+-------+      P[r1][c1]     = A

D = (A+B+C+D) - (A+B) - (A+C) + A      A was subtracted twice, so add it back once
```

### Solution

```java
public class NeighborhoodSum {
    private final long[][] prefix;
    private final int rows, cols;

    public NeighborhoodSum(int[][] m) {
        rows = m.length;
        cols = rows == 0 ? 0 : m[0].length;
        prefix = new long[rows + 1][cols + 1];
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                prefix[i + 1][j + 1] = m[i][j] + prefix[i][j + 1]
                        + prefix[i + 1][j] - prefix[i][j];
            }
        }
    }

    public long sum(int r, int c, int k) {
        if (r < 0 || r >= rows || c < 0 || c >= cols || k < 0) {
            throw new IllegalArgumentException("cell or radius out of range");
        }
        int r1 = Math.max(0, r - k), r2 = Math.min(rows - 1, r + k);
        int c1 = Math.max(0, c - k), c2 = Math.min(cols - 1, c + k);
        return prefix[r2 + 1][c2 + 1] - prefix[r1][c2 + 1]
                - prefix[r2 + 1][c1] + prefix[r1][c1];
    }
}
```

### Complexity

| Approach | Build | Per query | Space |
|---|---|---|---|
| Direct loops | none | O(k²) | O(1) |
| 2D prefix sums | O(rows·cols) | **O(1)** | O(rows·cols) |

Use `long` in the table: summing many `int` values overflows quickly.

## Q47. Implement an iterator that traverses a nested list as a flat sequence.

### Understand the problem

`[1, [2, [3, 4]], [], 5]` → `1, 2, 3, 4, 5`.

Each element is either an integer or a list of elements (nested to any depth). Implement `hasNext()` and `next()`.

### Approach: a stack of iterators (lazy)

Flattening everything up front works but uses O(n) memory and does all the work even if the caller reads only one element. A **lazy** iterator does work only when asked.

1. Keep a stack of iterators. Start with the iterator of the outer list.
2. In `hasNext()`: look at the top iterator.
3. If it is exhausted, pop it and continue.
4. If its next element is a **list**, push that list's iterator and continue.
5. If its next element is an **integer**, keep it as the "ready" value and return `true`.
6. `next()` calls `hasNext()`, then returns and clears the ready value.

### Picture

```text
[1, [2, [3, 4]], [], 5]

stack (top on the right)               ready
[outer]                                1        -> next() = 1
[outer] sees [2,[3,4]] -> push         
[outer, it(2,[3,4])]                   2        -> next() = 2
[outer, it(..)] sees [3,4] -> push
[outer, it(..), it(3,4)]               3        -> next() = 3
                                       4        -> next() = 4
it(3,4) empty -> pop; it(..) empty -> pop
[outer] sees [] -> push it([]) -> empty -> pop
[outer]                                5        -> next() = 5
[outer] empty -> pop -> stack empty -> hasNext() = false
```

### Solution

```java
public sealed interface Nested permits Nested.Num, Nested.Group {
    record Num(int value) implements Nested {}
    record Group(List<Nested> items) implements Nested {}
}

public class FlatIterator implements Iterator<Integer> {
    private final Deque<Iterator<Nested>> stack = new ArrayDeque<>();
    private Integer ready;                          // the next value, if already found

    public FlatIterator(List<Nested> list) {
        stack.push(list.iterator());
    }

    @Override
    public boolean hasNext() {
        while (ready == null && !stack.isEmpty()) {
            Iterator<Nested> top = stack.peek();
            if (!top.hasNext()) {
                stack.pop();                         // this level is finished
                continue;
            }
            switch (top.next()) {
                case Nested.Num n -> ready = n.value();
                case Nested.Group g -> stack.push(g.items().iterator());   // go deeper
            }
        }
        return ready != null;
    }

    @Override
    public Integer next() {
        if (!hasNext()) throw new NoSuchElementException();
        Integer value = ready;
        ready = null;
        return value;
    }
}
```

### Design points worth saying

- **`hasNext()` must be safe to call many times** without skipping elements. Storing the value in `ready` makes that true.
- Empty nested lists (`[]`, `[[[]]]`) must not make `hasNext()` return `true`. The loop keeps going until it finds a real number.
- `next()` with nothing left throws `NoSuchElementException`, as the `Iterator` contract requires.
- Java 21 **sealed interface + records + pattern-matching `switch`** make the "number or list" type clear, and the compiler checks that both cases are handled.

### Complexity

- **Time:** O(n + L) in total over the whole iteration (n numbers, L lists). Each element is pushed and popped once.
- **Space:** O(d), where d is the nesting depth.

## Q48. Given an unordered collection of order records, find the most recent order for each user.

### Understand the problem

```text
orders:
  (o1, alice, 10:00)   (o2, bob, 09:30)   (o3, alice, 11:15)
  (o4, bob, 08:00)     (o5, carol, 12:00)

result: alice -> o3, bob -> o2, carol -> o5
```

Ask: what if two orders of the same user have the **same timestamp**? (Use a tie-breaker, such as the higher order ID, so the result is deterministic.) How many records: thousands in memory, or billions in a database?

### Approach: one pass, keep the best per user

1. Create a map from user ID to the best order so far.
2. For each order: if the user has no entry, or this order is newer (or equal time with a larger ID), replace the entry.
3. The map holds the answer.

### Picture

```text
o1 alice 10:00   map: alice=o1
o2 bob   09:30   map: alice=o1, bob=o2
o3 alice 11:15   11:15 > 10:00 -> alice=o3
o4 bob   08:00   08:00 < 09:30 -> keep bob=o2
o5 carol 12:00   map: alice=o3, bob=o2, carol=o5
```

### Solution

```java
public record Order(String orderId, String userId, Instant createdAt) {}

private static final Comparator<Order> RECENCY =
        Comparator.comparing(Order::createdAt).thenComparing(Order::orderId);

public static Map<String, Order> latestPerUser(Collection<Order> orders) {
    Map<String, Order> latest = new HashMap<>();
    for (Order o : orders) {
        latest.merge(o.userId(), o, BinaryOperator.maxBy(RECENCY));
    }
    return latest;
}
```

**Stream version** (same result):

```java
Map<String, Order> latest = orders.stream()
        .collect(Collectors.toMap(Order::userId, Function.identity(),
                BinaryOperator.maxBy(RECENCY)));
```

Avoid `groupingBy(..., maxBy(...))` here unless you want `Optional<Order>` values: it wraps each result in an `Optional`.

### At scale: do it in the database

With millions of rows, do not load them into Java. Use SQL:

```sql
SELECT order_id, user_id, created_at
FROM (
    SELECT o.*,
           ROW_NUMBER() OVER (PARTITION BY user_id
                              ORDER BY created_at DESC, order_id DESC) AS rn
    FROM orders o
) t
WHERE rn = 1;
```

An index on `(user_id, created_at DESC)` makes this fast. In streaming systems (Kafka Streams), the same idea is a **KTable** keyed by user, which keeps only the latest order per user.

### Complexity

- **Time:** O(n), one pass.
- **Space:** O(u), where u is the number of distinct users.

# Part 3: Advanced — Backtracking, Dynamic Programming, Graphs, and Data-Structure Design

## Q49. Generate all unique permutations of a string that may contain repeated characters.

### Understand the problem

`"aab"` → `"aab"`, `"aba"`, `"baa"` (3, not 3! = 6, because the two `a`s are the same).

### Approach: backtracking over sorted characters, skipping duplicates

Building a permutation = choosing a character for position 0, then position 1, and so on. Duplicates appear when we pick **identical characters in a different order** for the same position.

1. Sort the characters, so equal ones sit next to each other.
2. Keep a `used[]` array and a `current` builder.
3. At each position, try every unused character.
4. **Skip rule:** if `chars[i] == chars[i-1]` and `chars[i-1]` is **not** used, skip `i`. This means "equal characters are always used in left-to-right order", so each arrangement is built only once.
5. When `current` has all characters, record it.
6. After the recursive call, undo the choice (backtrack).

### Picture: decision tree for "aab" (sorted: a1 a2 b)

```text
                         ""
           /             |               \
         a1             a2               b
                     (skip: a1 not
                      used yet)
       /     \                          /     \
    a1a2    a1b                       ba1    ba2 (skip)
      |       |                         |
   a1a2b   a1ba2                      ba1a2

Results: "aab", "aba", "baa"
```

### Solution

```java
public static List<String> uniquePermutations(String s) {
    char[] chars = s.toCharArray();
    Arrays.sort(chars);
    List<String> result = new ArrayList<>();
    backtrack(chars, new boolean[chars.length], new StringBuilder(), result);
    return result;
}

private static void backtrack(char[] chars, boolean[] used,
                              StringBuilder current, List<String> result) {
    if (current.length() == chars.length) {
        result.add(current.toString());
        return;
    }
    for (int i = 0; i < chars.length; i++) {
        if (used[i]) continue;
        if (i > 0 && chars[i] == chars[i - 1] && !used[i - 1]) continue;  // skip twins
        used[i] = true;
        current.append(chars[i]);
        backtrack(chars, used, current, result);
        current.deleteCharAt(current.length() - 1);                       // undo
        used[i] = false;
    }
}
```

### Why not generate everything and put it in a Set?

It works, but it still generates all n! arrangements. For `"aaaaaaaaab"` that is 3.6 million strings to produce 10 unique ones. Pruning avoids that wasted work.

### Complexity

- **Time:** O(n · n!) in the worst case (all distinct), and far less with repeats. The number of unique results is n! / (c1! · c2! · ...).
- **Space:** O(n) recursion depth, plus the output.

## Q50. Solve Combination Sum II: find unique combinations of positive integers that reach a target, using each input occurrence at most once.

### Understand the problem

`candidates = [10, 1, 2, 7, 6, 1, 5]`, target 8 →
`[1, 1, 6]`, `[1, 2, 5]`, `[1, 7]`, `[2, 6]`.

Each element is used at most once, but the input has two `1`s, so `[1, 1, 6]` is allowed. `[1, 7]` must appear once, even though either `1` could be used.

### Approach: sorted backtracking with two prunes

1. Sort: `[1, 1, 2, 5, 6, 7, 10]`.
2. `backtrack(start, remaining)`: try each index `i` from `start`.
3. **Duplicate prune:** if `i > start` and `a[i] == a[i-1]`, skip. At the same depth, using the second `1` would repeat combinations already built with the first `1`.
4. **Size prune:** if `a[i] > remaining`, stop the loop. The array is sorted, so every later value is too big as well.
5. Choose `a[i]`, recurse with `i + 1` (each element used once) and `remaining - a[i]`, then undo.
6. When `remaining == 0`, record the combination.

### Picture (part of the tree)

```text
sorted: [1, 1, 2, 5, 6, 7, 10], target 8

start=0, rem=8
├─ 1 (idx0), rem 7
│   ├─ 1 (idx1), rem 6
│   │   ├─ 2, rem 4 -> 5 > 4 stop
│   │   └─ 6, rem 0 -> [1,1,6] <- found
│   ├─ 2, rem 5 -> 5, rem 0 -> [1,2,5] <- found
│   ├─ 5, rem 2 -> next 6 > 2 stop
│   ├─ 6, rem 1 -> stop
│   └─ 7, rem 0 -> [1,7] <- found
├─ 1 (idx1)  SKIPPED: same value as idx0 at this depth
├─ 2, rem 6 -> 6 -> [2,6] <- found
├─ 5, rem 3 -> 6 > 3 stop
└─ 6, 7: no partner; 10 > 8 -> stop the loop
```

### Solution

```java
public static List<List<Integer>> combinationSum2(int[] candidates, int target) {
    int[] a = candidates.clone();
    Arrays.sort(a);
    List<List<Integer>> result = new ArrayList<>();
    backtrack(a, 0, target, new ArrayDeque<>(), result);
    return result;
}

private static void backtrack(int[] a, int start, int remaining,
                              Deque<Integer> path, List<List<Integer>> result) {
    if (remaining == 0) {
        result.add(new ArrayList<>(path));        // copy: path keeps changing
        return;
    }
    for (int i = start; i < a.length; i++) {
        if (i > start && a[i] == a[i - 1]) continue;   // same value at the same depth
        if (a[i] > remaining) break;                   // sorted: the rest are bigger
        path.addLast(a[i]);
        backtrack(a, i + 1, remaining - a[i], path, result);
        path.removeLast();
    }
}
```

**The difference from Combination Sum I** (unlimited reuse): there you recurse with `i`, not `i + 1`, and the input has no duplicates.

### Complexity

- **Time:** O(2ⁿ) in the worst case (each element is in or out), with large savings from pruning in practice.
- **Space:** O(n) recursion depth.

## Q51. Repeatedly reverse a number and add it to itself until a palindrome is reached. Handle overflow and a specified iteration limit.

### Understand the problem

```text
87 -> 87 + 78 = 165 -> 165 + 561 = 726 -> 726 + 627 = 1353 -> 1353 + 3531 = 4884 <- found
4 steps
```

Some numbers (196 is the famous one) are believed **never** to reach a palindrome. So we need:

- An **iteration limit** (stop and report failure).
- **Overflow handling**: sums grow fast and overflow `long` after a few dozen steps.

Ask: does the starting number count if it is already a palindrome? (Here: you must do at least one reverse-and-add, which is the classic "Lychrel" rule. State your choice.)

### Approach

1. Repeat up to `maxIterations` times:
2. ... reverse the digits of `n`,
3. ... add with `Math.addExact`, which throws `ArithmeticException` on overflow instead of silently wrapping to a negative number,
4. ... if the result is a palindrome, return it with the step count.
5. If the limit is reached, report "not found". If overflow happens, report "overflow", or switch to `BigInteger`.

### Picture

```text
n = 87, limit 10

step 1: 87   + 78   = 165    palindrome? no
step 2: 165  + 561  = 726    no
step 3: 726  + 627  = 1353   no
step 4: 1353 + 3531 = 4884   YES -> Result(4884, steps=4)
```

### Solution

```java
public sealed interface Outcome {
    record Found(long palindrome, int steps) implements Outcome {}
    record LimitReached(long last, int steps) implements Outcome {}
    record Overflow(long last, int steps) implements Outcome {}
}

public static Outcome reverseAndAdd(long n, int maxIterations) {
    if (n < 0) throw new IllegalArgumentException("negative input: " + n);
    long current = n;
    for (int step = 1; step <= maxIterations; step++) {
        try {
            current = Math.addExact(current, reverse(current));
        } catch (ArithmeticException e) {
            return new Outcome.Overflow(current, step - 1);
        }
        if (current == reverse(current)) {
            return new Outcome.Found(current, step);
        }
    }
    return new Outcome.LimitReached(current, maxIterations);
}

private static long reverse(long n) {
    long r = 0;
    while (n > 0) {
        r = Math.addExact(Math.multiplyExact(r, 10), n % 10);  // reversing can overflow too
        n /= 10;
    }
    return r;
}
```

**Overflow in `reverse`:** `Long.MAX_VALUE` reversed is larger than `Long.MAX_VALUE`. `multiplyExact` and `addExact` throw, and the `try` catches it.

### Unlimited size with BigInteger

```java
BigInteger current = BigInteger.valueOf(n);
for (int step = 1; step <= maxIterations; step++) {
    String digits = new StringBuilder(current.toString()).reverse().toString();
    BigInteger reversed = new BigInteger(digits);
    current = current.add(reversed);
    String s = current.toString();
    if (s.contentEquals(new StringBuilder(s).reverse())) return step;
}
```

### Complexity

- **Time:** O(L · d), where L is the iteration limit and d is the number of digits (each reverse and check is O(d)).
- **Space:** O(1) with `long`, O(d) with `BigInteger`.

## Q52. Find the length of the longest increasing subsequence. Compare a straightforward solution with a more efficient approach.

### Understand the problem

`[10, 9, 2, 5, 3, 7, 101, 18]` → `[2, 3, 7, 18]` (or `[2, 5, 7, 101]`), length **4**. A subsequence keeps the order but may skip elements. "Increasing" here means strictly increasing.

### Approach 1: dynamic programming, O(n²)

`dp[i]` = length of the longest increasing subsequence that **ends at index i**.

1. Every `dp[i]` starts at 1 (the element alone).
2. For each `i`, look at every earlier `j`. If `a[j] < a[i]`, then `a[i]` can extend the sequence ending at `j`: `dp[i] = max(dp[i], dp[j] + 1)`.
3. The answer is the largest `dp[i]`.

```text
a:   10   9   2   5   3   7   101   18
dp:   1   1   1   2   2   3    4     4

dp[3] (5):  earlier smaller: 2 (dp 1)               -> 2
dp[5] (7):  earlier smaller: 2(1), 5(2), 3(2)        -> 3
dp[6] (101): earlier smaller: all, best is 7 (dp 3)  -> 4
Answer: 4
```

```java
public static int lisQuadratic(int[] a) {
    int[] dp = new int[a.length];
    int best = 0;
    for (int i = 0; i < a.length; i++) {
        dp[i] = 1;
        for (int j = 0; j < i; j++) {
            if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        }
        best = Math.max(best, dp[i]);
    }
    return best;
}
```

### Approach 2: patience sorting with binary search, O(n log n)

Keep an array `tails`: `tails[len]` = the **smallest possible last value** of an increasing subsequence of length `len + 1`. A smaller tail is always better, because it leaves more room to extend.

1. For each value `x`, binary-search the first tail that is **≥ x**.
2. If there is none, `x` extends the longest sequence: append it.
3. Otherwise, replace that tail with `x` (same length, smaller ending).
4. The answer is the size of `tails`.

### Picture

```text
x      tails                 action
10     [10]                  append
9      [9]                   replace 10 (9 is a better length-1 ending)
2      [2]                   replace 9
5      [2, 5]                append
3      [2, 3]                replace 5
7      [2, 3, 7]             append
101    [2, 3, 7, 101]        append
18     [2, 3, 7, 18]         replace 101

Length = 4
```

Note: `tails` is **not** itself the subsequence (it can mix values from different sequences); only its **length** is the answer.

```java
public static int lisFast(int[] a) {
    int[] tails = new int[a.length];
    int size = 0;
    for (int x : a) {
        int lo = 0, hi = size;                  // first index with tails[i] >= x
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (tails[mid] < x) lo = mid + 1; else hi = mid;
        }
        tails[lo] = x;
        if (lo == size) size++;
    }
    return size;
}
```

For **non-decreasing** subsequences (duplicates allowed), search for the first tail **greater than** x instead.

### Comparison

| Approach | Time | Space | Gives the actual sequence? |
|---|---|---|---|
| DP | O(n²) | O(n) | Yes: keep a `parent[i]` and walk back |
| Patience + binary search | O(n log n) | O(n) | Yes, with extra index and parent arrays |

For n = 100,000: O(n²) is 10 billion steps (too slow), while O(n log n) is about 1.7 million.

## Q53. Given coin denominations and a target amount, find the minimum number of coins required, or report that the amount cannot be formed.

### Understand the problem

`coins = [1, 2, 5]`, amount 11 → **3** (5 + 5 + 1). `coins = [2]`, amount 3 → **-1** (impossible).

### Why greedy fails

"Always take the largest coin" works for normal currencies, but not in general: `coins = [1, 3, 4]`, amount 6. Greedy takes 4 + 1 + 1 = **3 coins**, but 3 + 3 = **2 coins** is better. So we use dynamic programming.

### Approach: bottom-up DP

`dp[x]` = the fewest coins needed to make amount `x`.

1. `dp[0] = 0`. Every other `dp[x]` starts as "infinity" (we use `amount + 1`, which is more than any real answer).
2. For each amount `x` from 1 to the target, try every coin `c ≤ x`: `dp[x] = min(dp[x], dp[x - c] + 1)`.
3. If `dp[target]` is still "infinity", return -1.

### Picture

```text
coins = [1, 2, 5], amount = 11

x:    0  1  2  3  4  5  6  7  8  9  10  11
dp:   0  1  1  2  2  1  2  2  3  3   2   3

dp[11] = min( dp[10]+1 (coin 1) = 3,
              dp[9]+1  (coin 2) = 4,
              dp[6]+1  (coin 5) = 3 )  = 3
```

### Solution

```java
public static int minCoins(int[] coins, int amount) {
    if (amount < 0) throw new IllegalArgumentException("negative amount");
    int inf = amount + 1;
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, inf);
    dp[0] = 0;
    for (int x = 1; x <= amount; x++) {
        for (int c : coins) {
            if (c <= x && dp[x - c] + 1 < dp[x]) {
                dp[x] = dp[x - c] + 1;
            }
        }
    }
    return dp[amount] == inf ? -1 : dp[amount];
}
```

### Returning the actual coins

Keep `lastCoin[x]` = the coin that gave the best `dp[x]`. Then walk back: `x -= lastCoin[x]` until 0, collecting the coins.

### Related variant

**Number of ways** to make the amount (not the fewest coins): `ways[x] += ways[x - c]`, with the **coin loop outside** the amount loop, so that `1+2` and `2+1` count as one way.

### Complexity

- **Time:** O(amount × number of coins).
- **Space:** O(amount).

In real payment systems, amounts are stored as **integer minor units** (paise, cents), never as `double`, so this DP works directly on them.

## Q54. Calculate how much rainwater can be trapped between bars of different heights.

### Understand the problem

`[0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]` → **6** units.

```text
level 3                       #
level 2           #  ~  ~  ~  #  #  ~  #
level 1     #  ~  #  #  ~  #  #  #  #  #  #
index    0  1  2  3  4  5  6  7  8  9 10 11
height   0  1  0  2  1  0  1  3  2  1  2  1

# = bar,  ~ = trapped water (4 cells on level 2 + 2 cells on level 1 = 6)
```

### Key idea

Water above bar `i` = `min(highest bar on its left, highest bar on its right) - height[i]`, if positive. The water level is set by the **lower** of the two walls.

### Approach: two pointers (O(1) space)

1. `left` at the start, `right` at the end. Track `leftMax` and `rightMax`.
2. If `height[left] < height[right]`: the right side has a wall at least as tall as `height[left]`, so the **left** wall decides the water at `left`. If `height[left] ≥ leftMax`, update `leftMax`; otherwise add `leftMax - height[left]`. Move `left` right.
3. Otherwise, do the same on the right side and move `right` left.
4. Stop when the pointers meet.

### Picture (every step)

```text
h = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]   (indexes 0..11)

 L   R   h[L] h[R]  side moved   max on that side   water added   total
 0  11    0    1    left         leftMax  = 0        0             0
 1  11    1    1    right        rightMax = 1        0             0
 1  10    1    2    left         leftMax  = 1        0             0
 2  10    0    2    left         leftMax  = 1        1 - 0 = 1     1
 3  10    2    2    right        rightMax = 2        0             1
 3   9    2    1    right        rightMax = 2        2 - 1 = 1     2
 3   8    2    2    right        rightMax = 2        0             2
 3   7    2    3    left         leftMax  = 2        0             2
 4   7    1    3    left         leftMax  = 2        2 - 1 = 1     3
 5   7    0    3    left         leftMax  = 2        2 - 0 = 2     5
 6   7    1    3    left         leftMax  = 2        2 - 1 = 1     6
 7   7    L meets R -> stop.  Answer: 6
```

### Solution

```java
public static long trap(int[] h) {
    int left = 0, right = h.length - 1;
    int leftMax = 0, rightMax = 0;
    long water = 0;
    while (left < right) {
        if (h[left] < h[right]) {
            if (h[left] >= leftMax) leftMax = h[left];
            else water += leftMax - h[left];
            left++;
        } else {
            if (h[right] >= rightMax) rightMax = h[right];
            else water += rightMax - h[right];
            right--;
        }
    }
    return water;
}
```

### Other approaches

| Approach | Time | Space |
|---|---|---|
| For each bar, scan left and right for maxima | O(n²) | O(1) |
| Precompute `leftMax[]` and `rightMax[]` arrays | O(n) | O(n) |
| Monotonic stack (fills "basins" layer by layer) | O(n) | O(n) |
| **Two pointers** | **O(n)** | **O(1)** |

The prefix-array version is the easiest to explain first; then show two pointers as the space optimisation.

## Q55. Validate a bracket string containing `{`, `}`, and `*`, where `*` may represent an opening bracket, closing bracket, or an empty string.

### Understand the problem

- `"{*}"` → valid (`*` = empty). `"{*}}"` → valid (`*` = `{`). `"{{*"` → valid? `*` can close only one, so one `{` stays open: **invalid**.
- `"*}"` → valid (`*` = `{`). `"}*"` → invalid (a `}` before any opener).

### Approach: track the range of possible open counts (greedy)

We do not know what each `*` is, so we track the **minimum** and **maximum** number of unclosed `{` that are possible.

1. `lo` = fewest open brackets possible, `hi` = most possible.
2. `{` → `lo++`, `hi++`.
3. `}` → `lo--`, `hi--`.
4. `*` → `lo--` (treat it as `}`), `hi++` (treat it as `{`).
5. If `hi < 0`, there are too many `}` even if every `*` is `{`: invalid.
6. Keep `lo` at least 0 (a negative open count is not a real state; we just choose a different meaning for an earlier `*`).
7. At the end, the string is valid if `lo == 0` (some choice closes everything).

### Picture

```text
"{*}}"
char   lo  hi
{      1   1
*      0   2      (* as '}' -> 0, as '{' -> 2)
}      0   1      lo would be -1 -> clamp to 0
}      0   0      lo -1 -> clamp 0, hi 0 >= 0
end: lo == 0 -> VALID   (choice: * = '{')

"{{*"
{      1   1
{      2   2
*      1   3
end: lo = 1 -> INVALID (at least one '{' cannot be closed)
```

### Solution

```java
public static boolean isValidWithStars(String s) {
    int lo = 0, hi = 0;
    for (char c : s.toCharArray()) {
        switch (c) {
            case '{' -> { lo++; hi++; }
            case '}' -> { lo--; hi--; }
            case '*' -> { lo--; hi++; }
            default -> throw new IllegalArgumentException("unexpected: " + c);
        }
        if (hi < 0) return false;          // too many '}' whatever the stars are
        lo = Math.max(lo, 0);
    }
    return lo == 0;
}
```

### Alternative: two stacks of indexes

Push indexes of `{` on one stack and `*` on another. On `}`, pop a `{` if possible, else a `*`, else fail. At the end, match each remaining `{` with a `*` that comes **after** it. Same O(n) time, but O(n) space; the greedy range version needs O(1).

### Complexity

- **Time:** O(n).
- **Space:** O(1).

## Q56. Return the top `k` most frequent words, ordered by descending frequency and then ascending lexicographical order.

### Understand the problem

`["i", "love", "java", "i", "love", "code"]`, k = 2 → `["i", "love"]` (both appear twice; `"i"` comes first alphabetically).

### Approach: count, then a min-heap of size k

1. Count words with a `HashMap`.
2. Define the **"better"** order: higher count first; for equal counts, alphabetically smaller first.
3. Keep a **min-heap of size k** ordered so that the **worst** of the kept words is on top: lower count, or for equal counts, the alphabetically **larger** word.
4. Add each word; if the heap grows above k, remove the top (the worst).
5. Pop everything (worst first) and reverse the list.

### Picture

```text
counts: i=2, love=2, java=1, code=1      k = 2
heap top = the worst kept word

add i      heap: [i(2)]
add love   heap: [love(2), i(2)]        love is worse than i (same count, "love" > "i")
add java   heap: [java(1), i, love]  -> size 3 > 2, remove java (worst)
add code   heap: [code(1), ...]      -> remove code

pop order (worst first): love, i  -> reverse -> [i, love]
```

### Solution

```java
public static List<String> topKFrequent(String[] words, int k) {
    Map<String, Integer> count = new HashMap<>();
    for (String w : words) count.merge(w, 1, Integer::sum);

    Comparator<Map.Entry<String, Integer>> worstFirst =
            Map.Entry.<String, Integer>comparingByValue()  // lower count = worse
                    .thenComparing(Map.Entry.comparingByKey(Comparator.reverseOrder()));

    PriorityQueue<Map.Entry<String, Integer>> heap = new PriorityQueue<>(worstFirst);
    for (Map.Entry<String, Integer> e : count.entrySet()) {
        heap.offer(e);
        if (heap.size() > k) heap.poll();
    }

    LinkedList<String> result = new LinkedList<>();
    while (!heap.isEmpty()) result.addFirst(heap.poll().getKey());  // reverse while popping
    return result;
}
```

### Other approaches

| Approach | Time | When |
|---|---|---|
| Sort all distinct words | O(n + u log u) | Simple; fine when u (distinct words) is small |
| Min-heap of size k | O(n + u log k) | k much smaller than u |
| Bucket sort by count | O(n + u log u) for sorting within buckets | Counts are bounded by n |

A sort-based version is often clearest in an interview:

```java
return count.entrySet().stream()
        .sorted(Map.Entry.<String, Integer>comparingByValue().reversed()
                .thenComparing(Map.Entry.comparingByKey()))
        .limit(k)
        .map(Map.Entry::getKey)
        .toList();
```

### Complexity

- **Time:** O(n) counting + O(u log k) heap.
- **Space:** O(u) for the counts + O(k) for the heap.

## Q57. Continuously maintain the top `k` most frequent items in an incoming event stream.

### Understand the problem

Events arrive one by one (product views, search terms, error codes). At any moment, `topK()` must return the k most frequent items so far.

Clarify first, because the answer depends on it:

| Question | Why it matters |
|---|---|
| How many distinct items? Thousands or billions? | Decides whether exact counting fits in memory |
| All time, or the last 5 minutes? | A time window needs expiry (see Q73) |
| Exact, or approximate is fine? | Approximate algorithms use far less memory |
| How often is `topK()` called compared to `add()`? | Decides where to put the work |

### Approach A (exact, items fit in memory): counts + ordered set

1. `count` map: item → frequency.
2. A `TreeSet` ordered by (frequency descending, then item name) holds every item. It always knows the order.
3. `add(item)`: remove the item from the tree with its **old** count, increase the count, re-insert it. That is O(log u).
4. `topK()`: read the first k entries of the tree. O(k).

**Important trap:** an element's sort key must not change while it is inside a `TreeSet`. Always **remove, then update, then re-insert**. That is why the tree stores immutable `(item, count)` records.

### Picture

```text
k = 2
add A   counts {A:1}            tree: (A,1)
add B   counts {A:1,B:1}        tree: (A,1) (B,1)
add B   remove (B,1), insert (B,2)
                                tree: (B,2) (A,1)
add C   tree: (B,2) (A,1) (C,1)
add A   remove (A,1), insert (A,2)
                                tree: (A,2) (B,2) (C,1)   tie -> by name
topK(2) -> [A, B]
```

### Solution A

```java
public class TopKTracker<T extends Comparable<T>> {
    private record Entry<T>(T item, long count) {}

    private final Map<T, Long> counts = new HashMap<>();
    private final TreeSet<Entry<T>> ranking = new TreeSet<>(
            Comparator.<Entry<T>>comparingLong(Entry::count).reversed()
                    .thenComparing(Entry::item));

    public synchronized void add(T item) {
        long old = counts.getOrDefault(item, 0L);
        if (old > 0) ranking.remove(new Entry<>(item, old));   // remove with the OLD key
        counts.put(item, old + 1);
        ranking.add(new Entry<>(item, old + 1));
    }

    public synchronized List<T> topK(int k) {
        return ranking.stream().limit(k).map(Entry::item).toList();
    }
}
```

`synchronized` keeps the map and the tree consistent when events come from several threads. At high event rates, put events on a queue and update the tracker from **one** thread instead (single-writer).

### Approach B (huge streams): approximate counting

When there are too many distinct items to count exactly (all search queries on a big site):

- **Count-Min Sketch:** a small fixed-size grid of counters that **estimates** each item's count. It can over-count, never under-count. Combine it with a **min-heap of size k** of the current heavy hitters.
- **Space-Saving / Misra-Gries:** keep only m counters; when a new item arrives and the counters are full, replace the smallest one. Good accuracy for the true top items.

### At system scale

Shard the stream by item key (for example, Kafka partitions), count per shard, and merge the per-shard top-k lists. The merged answer can miss an item that is "medium" everywhere but large overall, so each shard should keep more than k candidates (for example 2k to 10k). That is a known trade-off to mention.

### Complexity (Approach A)

- `add`: O(log u). `topK`: O(k). Space: O(u) for u distinct items.

## Q58. Maintain the kth-largest number as new numbers arrive in a stream.

### Understand the problem

k = 3, initial numbers `[4, 5, 8, 2]`. Then `add(3)` → 4, `add(5)` → 5, `add(10)` → 5, `add(9)` → 8, `add(4)` → 8.

### Approach: a min-heap that keeps only the k largest

1. Keep a min-heap of size **at most k**. It holds the k largest numbers seen so far.
2. Its **top** (smallest of them) is the kth largest.
3. On `add(x)`: if the heap has fewer than k items, add `x`. Otherwise, if `x` is larger than the top, replace the top with `x`. Smaller numbers can never become the kth largest, so we drop them.

### Picture

```text
k = 3, start [4, 5, 8, 2]   heap keeps 3 largest: [4, 5, 8]  top = 4

add 3   3 < top 4 -> ignore        heap [4, 5, 8]   answer 4
add 5   5 > 4 -> replace 4         heap [5, 5, 8]   answer 5
add 10  10 > 5 -> replace 5        heap [5, 8, 10]  answer 5
add 9   9 > 5 -> replace 5         heap [8, 9, 10]  answer 8
add 4   4 < 8 -> ignore            heap [8, 9, 10]  answer 8
```

### Solution

```java
public class KthLargest {
    private final int k;
    private final PriorityQueue<Integer> heap;

    public KthLargest(int k, int[] initial) {
        if (k < 1) throw new IllegalArgumentException("k must be >= 1");
        this.k = k;
        this.heap = new PriorityQueue<>(k);
        for (int x : initial) add(x);
    }

    /** Returns the kth largest so far, or empty if fewer than k numbers arrived. */
    public OptionalInt add(int x) {
        if (heap.size() < k) {
            heap.offer(x);
        } else if (x > heap.peek()) {
            heap.poll();
            heap.offer(x);
        }
        return heap.size() < k ? OptionalInt.empty() : OptionalInt.of(heap.peek());
    }
}
```

### Complexity

- **add:** O(log k). Ignored numbers cost O(1).
- **Space:** O(k), no matter how long the stream is. That is the key benefit over storing everything.

## Q59. Maintain the median of a continuously growing stream of numbers.

### Understand the problem

Numbers arrive: 5, 15, 1, 3. Medians after each: 5, 10, 5, 4.

### Approach: two heaps

Split the numbers into a **lower half** and an **upper half**:

- `low` is a **max-heap** (its top is the largest of the small numbers).
- `high` is a **min-heap** (its top is the smallest of the large numbers).

Keep their sizes equal, or let `low` have one extra. Then the median is either `low.top`, or the average of both tops.

1. Add the new number to `low`.
2. Move `low`'s top to `high`. This guarantees every number in `low` is ≤ every number in `high`.
3. If `high` is now bigger than `low`, move `high`'s top back to `low`.
4. Median: if `low` is bigger, `low.top`; otherwise `(low.top + high.top) / 2`.

### Picture

```text
add 5:   low [5]        high []        median 5
add 15:  low [5]        high [15]      median (5 + 15) / 2 = 10
add 1:   low [5, 1]     high [15]      median 5     (low has one extra)
add 3:   push 3 to low -> low top 5 -> move 5 to high
         low [3, 1]     high [5, 15]   median (3 + 5) / 2 = 4

          low (max-heap)   |   high (min-heap)
          ... 1  3         |   5  15 ...
                      top -+- top
                  median lives here
```

### Solution

```java
public class RunningMedian {
    private final PriorityQueue<Integer> low =
            new PriorityQueue<>(Comparator.reverseOrder());          // max-heap
    private final PriorityQueue<Integer> high = new PriorityQueue<>();

    public void add(int x) {
        low.offer(x);
        high.offer(low.poll());                 // the largest small number moves up
        if (high.size() > low.size()) {
            low.offer(high.poll());             // keep low >= high in size
        }
    }

    public double median() {
        if (low.isEmpty()) throw new IllegalStateException("no numbers yet");
        if (low.size() > high.size()) return low.peek();
        return ((long) low.peek() + high.peek()) / 2.0;    // long: avoids int overflow
    }
}
```

### Variations a lead may be asked about

- **Sliding-window median** (only the last N numbers): numbers must also be **removed**. `PriorityQueue.remove(Object)` is O(N), so use two `TreeMap<Integer, Integer>` counters (or a balanced tree with counts) to remove in O(log N).
- **Percentiles of huge latency streams** (p50, p99 over millions of requests): exact heaps use too much memory. Use a histogram (**HdrHistogram**) or a **t-digest** sketch. Micrometer and Prometheus use histogram buckets for exactly this.

### Complexity

- **add:** O(log n). **median:** O(1).
- **Space:** O(n).

## Q60. Merge `k` sorted linked lists or sorted input streams efficiently.

### Understand the problem

```text
list 1: 1 -> 4 -> 5
list 2: 1 -> 3 -> 4
list 3: 2 -> 6
merged: 1 -> 1 -> 2 -> 3 -> 4 -> 4 -> 5 -> 6
```

### Approach: a min-heap of the current heads

1. Put the **first node of each list** into a min-heap ordered by value.
2. Remove the smallest node from the heap and append it to the result.
3. If that node has a `next`, push `next` into the heap.
4. Repeat until the heap is empty.

The heap never holds more than k nodes, one per list.

### Picture

```text
heap: [1(L1), 1(L2), 2(L3)]
pop 1(L1) -> result 1            push 4(L1)   heap [1(L2), 2, 4]
pop 1(L2) -> result 1 1          push 3(L2)   heap [2, 3, 4]
pop 2(L3) -> result 1 1 2        push 6(L3)   heap [3, 4, 6]
pop 3     -> 1 1 2 3             push 4(L2)   heap [4, 4, 6]
pop 4     -> 1 1 2 3 4           push 5(L1)   heap [4, 5, 6]
pop 4     -> 1 1 2 3 4 4         (L2 done)    heap [5, 6]
pop 5, pop 6 -> 1 1 2 3 4 4 5 6
```

### Solution (linked lists)

```java
public static ListNode mergeK(List<ListNode> lists) {
    PriorityQueue<ListNode> heap = new PriorityQueue<>(Comparator.comparingInt(n -> n.val));
    for (ListNode head : lists) {
        if (head != null) heap.offer(head);
    }
    ListNode dummy = new ListNode(0), tail = dummy;
    while (!heap.isEmpty()) {
        ListNode smallest = heap.poll();
        tail.next = smallest;
        tail = smallest;
        if (smallest.next != null) heap.offer(smallest.next);
    }
    return dummy.next;
}
```

### Solution (generic sorted streams, for example files or Kafka partitions)

```java
public static <T> void mergeK(List<Iterator<T>> sources, Comparator<T> cmp,
                              Consumer<T> sink) {
    record Head<T>(T value, Iterator<T> source) {}
    PriorityQueue<Head<T>> heap =
            new PriorityQueue<>((a, b) -> cmp.compare(a.value(), b.value()));
    for (Iterator<T> it : sources) {
        if (it.hasNext()) heap.offer(new Head<>(it.next(), it));
    }
    while (!heap.isEmpty()) {
        Head<T> h = heap.poll();
        sink.accept(h.value());
        if (h.source().hasNext()) heap.offer(new Head<>(h.source().next(), h.source()));
    }
}
```

This is how **external merge sort** works (sort chunks that fit in memory, then k-way merge them), and how databases and LSM trees merge sorted files.

### Alternative: divide and conquer

Merge lists in pairs (1+2, 3+4, ...), then merge the results, like merge sort. Also O(N log k), and it needs no heap.

### Complexity

- **Time:** O(N log k), where N is the total number of nodes. Merging one list at a time would be O(N·k).
- **Space:** O(k) for the heap.

## Q61. Implement Dijkstra's shortest-path algorithm for a graph with nonnegative edge weights.

### Understand the problem

Find the shortest distance from a source to every node, where each edge has a cost ≥ 0 (travel time, network latency).

```text
Edges (two-way): A-B 4, A-C 1, C-B 2, B-D 1, D-E 5

   A ----4---- B ----1---- D ----5---- E
    \         /
     1       2
      \     /
         C

Shortest from A: A=0, C=1, B=3 (via C), D=4, E=9
```

### Approach: always settle the closest unvisited node

1. `dist[source] = 0`, all others infinity. Put `(source, 0)` in a min-heap.
2. Pop the node with the smallest distance. If that entry is **stale** (larger than the best known distance), skip it.
3. For each neighbour: if `dist[node] + weight < dist[neighbour]`, update it and push the new pair.
4. Repeat until the heap is empty.

**Why nonnegative weights?** Once a node is popped with the smallest distance, no later path can be shorter, because adding a nonnegative edge never decreases a total. A negative edge breaks that guarantee (use **Bellman-Ford** then).

### Picture

```text
heap (dist, node)          settled   dist A  B  C  D  E
[(0,A)]                              0   ∞  ∞  ∞  ∞
pop A -> B=4, C=1          A         0   4  1  ∞  ∞
[(1,C),(4,B)]
pop C -> B via C = 1+2=3 < 4, update
                           A C       0   3  1  ∞  ∞
[(3,B),(4,B)]
pop B(3) -> D = 3+1 = 4    A C B     0   3  1  4  ∞
[(4,B),(4,D)]
pop B(4): stale (4 > 3), skip
pop D(4) -> E = 4+5 = 9    A C B D   0   3  1  4  9
pop E(9)                   all settled
```

### Solution

```java
public record Edge(int to, long weight) {}

public static long[] dijkstra(List<List<Edge>> graph, int source) {
    int n = graph.size();
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[source] = 0;
    PriorityQueue<long[]> heap = new PriorityQueue<>(Comparator.comparingLong(e -> e[0]));
    heap.offer(new long[] {0, source});
    while (!heap.isEmpty()) {
        long[] top = heap.poll();
        long d = top[0];
        int u = (int) top[1];
        if (d > dist[u]) continue;                     // stale entry: a shorter path won
        for (Edge e : graph.get(u)) {
            long candidate = d + e.weight();
            if (candidate < dist[e.to()]) {
                dist[e.to()] = candidate;
                heap.offer(new long[] {candidate, e.to()});
            }
        }
    }
    return dist;                                       // Long.MAX_VALUE = unreachable
}
```

**Getting the path, not only the distance:** keep `prev[v] = u` whenever you update `dist[v]`, then walk back from the target.

Java's `PriorityQueue` has no "decrease key", so we push a new entry and skip stale ones. That is the standard, simple way.

### Complexity

- **Time:** O((V + E) log V) with a binary heap.
- **Space:** O(V + E).

**Real uses:** routing (maps, network packets), cheapest currency-conversion paths (with log weights), and least-latency service paths.

## Q62. Detect cycles in a directed service-dependency graph and identify references to nonexistent services.

### Understand the problem

Input: each service lists the services it depends on.

```text
orders    -> [payments, inventory]
payments  -> [fraud, ledger]
fraud     -> [orders]          <- cycle: orders -> payments -> fraud -> orders
inventory -> [warehouse]       <- "warehouse" is not defined: missing reference
ledger    -> []
```

Output: (1) every missing service reference, (2) the cycles, ideally with the exact path, so a person can fix them.

### Approach: DFS with three colours

| Colour | Meaning |
|---|---|
| WHITE | Not visited yet |
| GRAY | On the **current** DFS path (we are inside it) |
| BLACK | Fully explored; no cycle goes through it from here |

1. First pass: for every dependency name, check that it is a defined service. Collect missing ones.
2. Run DFS from each WHITE service. Mark it GRAY and keep a path stack.
3. For each dependency: if it is GRAY, we found a **back edge**, which means a cycle. The cycle is the path from that dependency to the current node.
4. When all dependencies are done, mark the node BLACK and pop it from the path.

### Picture

```text
DFS(orders)        path: [orders]                     orders=GRAY
 DFS(payments)     path: [orders, payments]
  DFS(fraud)       path: [orders, payments, fraud]
   dep orders is GRAY -> CYCLE: orders -> payments -> fraud -> orders
  fraud BLACK
  DFS(ledger) -> no deps -> BLACK
 payments BLACK
 DFS(inventory)    dep "warehouse" missing (found in pass 1), skip
 orders BLACK
```

### Solution

```java
public record Report(Set<String> missing, List<List<String>> cycles) {}

public static Report analyse(Map<String, List<String>> deps) {
    Set<String> missing = new TreeSet<>();
    deps.values().forEach(list -> list.stream()
            .filter(d -> !deps.containsKey(d)).forEach(missing::add));

    Map<String, Integer> color = new HashMap<>();          // 0 white, 1 gray, 2 black
    List<List<String>> cycles = new ArrayList<>();
    Deque<String> path = new ArrayDeque<>();
    for (String s : deps.keySet()) {
        if (color.getOrDefault(s, 0) == 0) dfs(s, deps, color, path, cycles);
    }
    return new Report(missing, cycles);
}

private static void dfs(String node, Map<String, List<String>> deps,
                        Map<String, Integer> color, Deque<String> path,
                        List<List<String>> cycles) {
    color.put(node, 1);
    path.addLast(node);
    for (String next : deps.getOrDefault(node, List.of())) {
        if (!deps.containsKey(next)) continue;              // missing: already reported
        int c = color.getOrDefault(next, 0);
        if (c == 1) {                                       // back edge -> cycle
            List<String> cycle = new ArrayList<>();
            boolean inCycle = false;
            for (String p : path) {
                if (p.equals(next)) inCycle = true;
                if (inCycle) cycle.add(p);
            }
            cycle.add(next);                                 // close the loop for display
            cycles.add(cycle);
        } else if (c == 0) {
            dfs(next, deps, color, path, cycles);
        }
    }
    path.removeLast();
    color.put(node, 2);
}
```

### Alternative: Kahn's algorithm (topological sort)

Count incoming edges; repeatedly remove nodes with no remaining dependencies. If some nodes are never removed, they are in or behind a cycle. Kahn's algorithm also gives a valid **startup or deploy order**, which is often the real goal. DFS is better when you must **show** the cycle path.

### Production notes

- For very large graphs, recursion depth can overflow the stack; use an explicit stack.
- Run this check in CI on service manifests (or Spring bean graphs, or Maven modules) and fail the build with the exact cycle path.

### Complexity

- **Time:** O(V + E).
- **Space:** O(V) for colours and the path.

## Q63. Solve Word Ladder: find the shortest sequence of valid one-letter transformations between two words.

### Understand the problem

`begin = "hit"`, `end = "cog"`, dictionary `["hot", "dot", "dog", "lot", "log", "cog"]`.

Shortest: `hit → hot → dot → dog → cog`, **5 words** (4 changes). Each step changes exactly one letter, and every intermediate word must be in the dictionary.

### Approach: BFS (shortest path in an unweighted graph)

Each word is a node; words one letter apart are connected. BFS finds the shortest path because it explores level by level.

1. Put the dictionary in a `Set`. If `end` is not in it, return 0.
2. BFS from `begin`, tracking the number of steps.
3. For each word, generate neighbours by changing each position to `a`-`z` (26 × L candidates). Keep those in the set.
4. **Remove a word from the set when it is queued**, so it is never visited twice.
5. When `end` is reached, return the step count.

### Picture

```text
level 1: hit
level 2: hot               (h_t: hot)
level 3: dot, lot          (_ot: dot, lot)
level 4: dog, log          (do_: dog;  lo_: log)
level 5: cog               (_og: cog) -> reached end at level 5
```

### Solution

```java
public static int ladderLength(String begin, String end, List<String> words) {
    Set<String> dict = new HashSet<>(words);
    if (!dict.contains(end)) return 0;
    Deque<String> queue = new ArrayDeque<>(List.of(begin));
    dict.remove(begin);
    int steps = 1;
    while (!queue.isEmpty()) {
        for (int size = queue.size(); size > 0; size--) {
            char[] w = queue.poll().toCharArray();
            for (int i = 0; i < w.length; i++) {
                char original = w[i];
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == original) continue;
                    w[i] = c;
                    String next = new String(w);
                    if (next.equals(end)) return steps + 1;
                    if (dict.remove(next)) queue.offer(next);   // visit each word once
                }
                w[i] = original;
            }
        }
        steps++;
    }
    return 0;                                                    // unreachable
}
```

### Optimisations worth mentioning

- **Bidirectional BFS:** search from both ends and always expand the smaller frontier. It explores far fewer words.
- **Wildcard buckets:** pre-group words by patterns like `h*t`, `*ot`. Neighbours become a map lookup instead of 26 × L tries. Good when the alphabet is large.
- **Return the path itself:** keep a `parent` map while searching, then walk back from `end`.

### Complexity

- **Time:** O(N · L · 26) with N words of length L (each word creates 26L candidates, each costing O(L) to build and hash, so O(N · L² · 26) to be precise).
- **Space:** O(N · L).

## Q64. Determine whether a binary tree contains duplicate subtrees.

### Understand the problem

Two subtrees are duplicates if they have the **same structure and the same values**.

```text
         1
        / \
       2   3
      /   / \
     4   2   4
        /
       4

The subtree "2 with left child 4" appears twice, and the leaf "4" appears three times.
Answer: true (and the duplicate roots are 2 and 4).
```

### Approach: serialise each subtree bottom-up and count the strings

1. Do a post-order DFS. For each node, build a key: `left-key, right-key, value`, with a marker such as `#` for null.
2. Store each key in a map with a count.
3. If a key's count reaches 2, a duplicate exists (record that root once).

The null markers matter: without them, a node with only a left child and a node with only a right child could produce the same key.

### Picture

```text
leaf 4:           "#,#,4"
node 2 (left 4):  "#,#,4,#,2"       ->  "(left),(right),value"
node 3:           "#,#,4,#,2" + "#,#,4" + "3"

keys seen:
  "#,#,4"        count 3   -> duplicate
  "#,#,4,#,2"    count 2   -> duplicate
```

### Solution

```java
public static List<TreeNode> findDuplicateSubtrees(TreeNode root) {
    Map<String, Integer> seen = new HashMap<>();
    List<TreeNode> duplicates = new ArrayList<>();
    serialize(root, seen, duplicates);
    return duplicates;                       // empty list = no duplicates
}

private static String serialize(TreeNode node, Map<String, Integer> seen,
                                List<TreeNode> duplicates) {
    if (node == null) return "#";
    String key = serialize(node.left, seen, duplicates) + ","
            + serialize(node.right, seen, duplicates) + "," + node.val;
    if (seen.merge(key, 1, Integer::sum) == 2) {   // report each shape once
        duplicates.add(node);
    }
    return key;
}
```

### Faster version: give each distinct subtree a small ID

Long keys cost O(n) each, so the total can reach O(n²). Instead, map the triple `(leftId, value, rightId)` to an integer ID. Each key is now short, and the total becomes O(n).

```java
private final Map<String, Integer> ids = new HashMap<>();
private final Map<Integer, Integer> counts = new HashMap<>();

private int id(TreeNode n, List<TreeNode> dups) {
    if (n == null) return 0;
    String triple = id(n.left, dups) + "," + n.val + "," + id(n.right, dups);
    int uid = ids.computeIfAbsent(triple, t -> ids.size() + 1);
    if (counts.merge(uid, 1, Integer::sum) == 2) dups.add(n);
    return uid;
}
```

### Complexity

- **String keys:** O(n²) time and space in the worst case.
- **ID version:** O(n) time and space.

## Q65. Serialize and deserialize a binary tree while preserving its structure and values.

### Understand the problem

Convert a tree to a string (to store it or send it over the network) and rebuild **exactly** the same tree from the string.

```text
      1
     / \
    2   3          serialize -> "1,2,#,#,3,4,#,#,5,#,#"
       / \
      4   5
```

### Approach: pre-order with null markers

A pre-order list **with** null markers identifies a tree uniquely (pre-order alone does not).

**Serialize**

1. Visit the node: write its value, or `#` for null.
2. Serialize the left subtree, then the right subtree.

**Deserialize**

1. Read the next token. If it is `#`, return null.
2. Otherwise create the node, then build its left subtree, then its right subtree, from the following tokens.

### Picture

```text
tokens: 1 2 # # 3 4 # # 5 # #

read 1 -> node 1, build left:
  read 2 -> node 2, build left:  read # -> null
                     build right: read # -> null
build right of 1:
  read 3 -> node 3, left:
     read 4 -> node 4, left #, right #
  right:
     read 5 -> node 5, left #, right #
Tree rebuilt exactly.
```

### Solution

```java
public final class TreeCodec {
    private static final String NULL = "#", SEP = ",";

    public static String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        Deque<TreeNode> stack = new ArrayDeque<>();
        // iterative pre-order: no StackOverflowError on deep trees
        stack.push(root == null ? NullNode.INSTANCE : root);
        while (!stack.isEmpty()) {
            TreeNode n = stack.pop();
            if (sb.length() > 0) sb.append(SEP);
            if (n == NullNode.INSTANCE) {
                sb.append(NULL);
                continue;
            }
            sb.append(n.val);
            stack.push(n.right == null ? NullNode.INSTANCE : n.right);  // right first,
            stack.push(n.left == null ? NullNode.INSTANCE : n.left);  // so left pops first
        }
        return sb.toString();
    }

    public static TreeNode deserialize(String data) {
        Iterator<String> tokens = Arrays.asList(data.split(SEP)).iterator();
        return build(tokens);
    }

    private static TreeNode build(Iterator<String> tokens) {
        String t = tokens.next();
        if (t.equals(NULL)) return null;
        TreeNode node = new TreeNode(Integer.parseInt(t));
        node.left = build(tokens);
        node.right = build(tokens);
        return node;
    }

    private static final class NullNode extends TreeNode {    // marker for "no child"
        static final NullNode INSTANCE = new NullNode();
        private NullNode() { super(0); }
    }
}
```

A simpler recursive `serialize` is perfectly fine in an interview:

```java
static void write(TreeNode n, StringBuilder sb) {
    if (n == null) { sb.append("#,"); return; }
    sb.append(n.val).append(',');
    write(n.left, sb);
    write(n.right, sb);
}
```

### Design notes a lead would add

- **Values with commas** (strings): escape them, or use length-prefixed tokens.
- **Format versioning:** if the format may change, start with a version marker.
- **Size:** for big trees, a binary format (or JSON for readability) may be better than CSV. Level-order (BFS) format, as LeetCode uses, works equally well.

### Complexity

- **Time:** O(n) for both directions.
- **Space:** O(n) for the string; O(h) recursion depth when deserializing.

## Q66. Implement an LRU cache with `O(1)` lookup and update operations.

### Understand the problem

An LRU (Least Recently Used) cache has a fixed capacity. When it is full and a new key arrives, it evicts the key that was **used longest ago**. Both `get` and `put` count as "use".

### Approach: HashMap + doubly linked list

- The **HashMap** finds a node by key in O(1).
- The **doubly linked list** keeps the usage order: most recent at the head, least recent at the tail. A node can be unlinked and moved in O(1) because it knows both neighbours.

1. `get(key)`: look up the node. If found, move it to the head and return its value.
2. `put(key, value)`: if the key exists, update the value and move the node to the head.
3. Otherwise create a node at the head. If the size exceeds capacity, remove the **tail** node from the list and from the map.

Two **sentinel nodes** (`head` and `tail`) mean we never check for null neighbours.

### Picture

```text
capacity 3          head <-> [most recent] ... [least recent] <-> tail

put(1)    head <-> 1 <-> tail
put(2)    head <-> 2 <-> 1 <-> tail
put(3)    head <-> 3 <-> 2 <-> 1 <-> tail
get(1)    head <-> 1 <-> 3 <-> 2 <-> tail        1 moved to the front
put(4)    full -> evict the tail node (2)
          head <-> 4 <-> 1 <-> 3 <-> tail
```

### Solution

```java
public class LruCache<K, V> {
    private final class Node {
        K key;
        V value;
        Node prev, next;
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node> map = new HashMap<>();
    private final Node head = new Node(null, null);   // sentinel: most recent side
    private final Node tail = new Node(null, null);   // sentinel: least recent side

    public LruCache(int capacity) {
        if (capacity < 1) throw new IllegalArgumentException("capacity must be >= 1");
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public synchronized Optional<V> get(K key) {
        Node n = map.get(key);
        if (n == null) return Optional.empty();
        moveToFront(n);
        return Optional.ofNullable(n.value);
    }

    public synchronized void put(K key, V value) {
        Node n = map.get(key);
        if (n != null) {
            n.value = value;
            moveToFront(n);
            return;
        }
        n = new Node(key, value);
        map.put(key, n);
        addFront(n);
        if (map.size() > capacity) {
            Node lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);           // why each node stores its key
        }
    }

    private void moveToFront(Node n) { unlink(n); addFront(n); }

    private void addFront(Node n) {
        n.prev = head;
        n.next = head.next;
        head.next.prev = n;
        head.next = n;
    }

    private void unlink(Node n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
    }
}
```

### The short Java answer (mention it too)

`LinkedHashMap` with **access order** already does this:

```java
public class SimpleLru<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    public SimpleLru(int capacity) {
        super(16, 0.75f, true);                 // true = order by access, not insertion
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

### Production notes

- **Concurrency:** `synchronized` is correct but becomes a bottleneck under heavy load, because even `get` changes the list. Real caches (**Caffeine**) use striped buffers and approximate LRU to avoid one global lock.
- In production, use Caffeine (or Redis with `maxmemory-policy allkeys-lru`) rather than a hand-written cache.

### Complexity

- `get` and `put`: **O(1)**.
- Space: O(capacity).

## Q67. Implement an LFU cache with efficient lookup, update, and eviction. Specify how frequency ties are resolved.

### Understand the problem

LFU (Least Frequently Used) evicts the key with the **lowest use count**. **Tie rule (state it):** among keys with the same lowest count, evict the **least recently used** one.

### Approach: three maps, all O(1)

- `values`: key → value.
- `counts`: key → use count.
- `buckets`: count → `LinkedHashSet` of keys with that count, in the order they reached it (oldest first, which handles the LRU tie rule).
- `minCount`: the smallest count that currently has keys.

1. `get(key)`: if present, **touch** it: move it from bucket `c` to bucket `c + 1`. If bucket `c` becomes empty and `c == minCount`, increase `minCount`.
2. `put(key, value)` for an existing key: update the value and touch it.
3. `put` for a new key: if full, evict the **first** key in `buckets[minCount]`. Insert the new key with count 1 and set `minCount = 1`.

### Picture

```text
capacity 2

put(A)     counts A:1             buckets 1:[A]           min=1
put(B)     counts A:1 B:1         buckets 1:[A, B]        min=1
get(A)     A moves to bucket 2    buckets 1:[B] 2:[A]     min=1
put(C)     full -> evict first of bucket min=1 -> B
           buckets 1:[C] 2:[A]    min=1
get(C)     buckets 2:[A, C]       bucket 1 empty -> min=2
put(D)     full -> evict first of bucket 2 -> A (same count as C, used longer ago)
           buckets 1:[D] 2:[C]    min=1
```

### Solution

```java
public class LfuCache<K, V> {
    private final int capacity;
    private final Map<K, V> values = new HashMap<>();
    private final Map<K, Integer> counts = new HashMap<>();
    private final Map<Integer, LinkedHashSet<K>> buckets = new HashMap<>();
    private int minCount;

    public LfuCache(int capacity) { this.capacity = capacity; }

    public synchronized Optional<V> get(K key) {
        if (!values.containsKey(key)) return Optional.empty();
        touch(key);
        return Optional.ofNullable(values.get(key));
    }

    public synchronized void put(K key, V value) {
        if (capacity <= 0) return;
        if (values.containsKey(key)) {
            values.put(key, value);
            touch(key);
            return;
        }
        if (values.size() >= capacity) {
            LinkedHashSet<K> lowest = buckets.get(minCount);
            K victim = lowest.iterator().next();          // oldest among the least used
            lowest.remove(victim);
            if (lowest.isEmpty()) buckets.remove(minCount);
            values.remove(victim);
            counts.remove(victim);
        }
        values.put(key, value);
        counts.put(key, 1);
        buckets.computeIfAbsent(1, c -> new LinkedHashSet<>()).add(key);
        minCount = 1;
    }

    private void touch(K key) {
        int c = counts.get(key);
        counts.put(key, c + 1);
        LinkedHashSet<K> bucket = buckets.get(c);
        bucket.remove(key);
        if (bucket.isEmpty()) {
            buckets.remove(c);
            if (minCount == c) minCount = c + 1;
        }
        buckets.computeIfAbsent(c + 1, x -> new LinkedHashSet<>()).add(key);
    }
}
```

### LRU vs LFU: when to choose which

| | LRU | LFU |
|---|---|---|
| Keeps | Recently used items | Often used items |
| Weakness | One big scan pushes out popular items | Old popular items stay forever ("cache pollution"); new items get evicted quickly |
| Fix used in practice | — | Counts that decay over time; **W-TinyLFU** (what Caffeine uses) combines both |

### Complexity

- `get` and `put`: **O(1)** average.
- Space: O(capacity).

## Q68. Design a data structure supporting insertion, deletion, lookup, and uniformly random element selection in average `O(1)` time.

### Understand the problem

Operations: `insert(x)`, `remove(x)`, `contains(x)`, `getRandom()` (every element equally likely). All average O(1).

- A `HashSet` gives O(1) insert, remove and lookup, but no O(1) random pick (no index access).
- An `ArrayList` gives O(1) random pick by index, but O(n) remove from the middle.

### Approach: ArrayList + HashMap of value → index

1. `insert(x)`: if present, return false. Append `x` to the list and store its index in the map.
2. `remove(x)`: find its index `i`. Move the **last** element into slot `i`, update that element's index in the map, then remove the last slot (O(1)). Remove `x` from the map.
3. `getRandom()`: return `list.get(random index)`.

### Picture: remove(20)

```text
list:  [10, 20, 30, 40]        map: 10->0, 20->1, 30->2, 40->3
                ^ i = 1

move last (40) into slot 1:
list:  [10, 40, 30, 40]        map: 40->1
remove the last slot:
list:  [10, 40, 30]            map: 10->0, 40->1, 30->2   (20 removed)

getRandom: index from 0..2, each element 1/3 chance
```

### Solution

```java
public class RandomizedSet<T> {
    private final List<T> items = new ArrayList<>();
    private final Map<T, Integer> indexOf = new HashMap<>();
    private final Random random = new Random();

    public boolean insert(T x) {
        if (indexOf.containsKey(x)) return false;
        indexOf.put(x, items.size());
        items.add(x);
        return true;
    }

    public boolean remove(T x) {
        Integer i = indexOf.remove(x);
        if (i == null) return false;
        T last = items.remove(items.size() - 1);   // O(1): removing the last element
        if (i < items.size()) {                    // x was not the last element
            items.set(i, last);
            indexOf.put(last, i);
        }
        return true;
    }

    public boolean contains(T x) { return indexOf.containsKey(x); }

    public T getRandom() {
        if (items.isEmpty()) throw new NoSuchElementException();
        return items.get(random.nextInt(items.size()));
    }
}
```

### Edge cases

- Removing the **last** element itself: the `i < items.size()` check stops us from writing it back.
- **Duplicates allowed** variant: map each value to a `Set<Integer>` of indexes. Then `getRandom()` is weighted by count, which is usually what "random element" means for a multiset.
- For multi-threaded use: `ThreadLocalRandom` and a lock (or a single-writer design).

### Complexity

- All operations: **O(1)** average.
- Space: O(n).

## Q69. Implement a time-based key-value store that retrieves the latest value recorded at or before a requested timestamp.

### Understand the problem

```text
set("price", "100", t=1)
set("price", "120", t=4)
get("price", 3) -> "100"   (latest at or before 3 is t=1)
get("price", 4) -> "120"
get("price", 0) -> null    (nothing recorded yet)
```

This is how **versioned config**, **price history** and **MVCC** databases (reading "as of" a time) work.

### Approach: per-key sorted map, use "floor" lookup

1. Store `key → TreeMap<timestamp, value>`.
2. `set`: put into that key's TreeMap.
3. `get(key, t)`: `floorEntry(t)` returns the entry with the greatest timestamp ≤ t, in O(log n).

If timestamps always arrive **in increasing order** (a common guarantee), a per-key `ArrayList` plus binary search is faster and uses less memory.

### Picture

```text
"price": TreeMap { 1 -> "100", 4 -> "120", 9 -> "150" }

get(price, 3):  floorEntry(3) -> walk: 4 > 3, so take 1 -> "100"
get(price, 9):  floorEntry(9) -> 9 -> "150"
get(price, 20): floorEntry(20) -> 9 -> "150"

timeline:  1-------4---------9----------->
           100     120       150
               ^3        ^ 7 -> "120"
```

### Solution

```java
public class TimeMap<K, V> {
    private final Map<K, NavigableMap<Long, V>> store = new ConcurrentHashMap<>();

    public void set(K key, V value, long timestamp) {
        store.computeIfAbsent(key, k -> new ConcurrentSkipListMap<>())
             .put(timestamp, value);
    }

    public Optional<V> get(K key, long timestamp) {
        NavigableMap<Long, V> history = store.get(key);
        if (history == null) return Optional.empty();
        Map.Entry<Long, V> e = history.floorEntry(timestamp);
        return e == null ? Optional.empty() : Optional.of(e.getValue());
    }
}
```

`ConcurrentSkipListMap` is a thread-safe sorted map, so readers and writers do not block each other.

### Design notes

- **Same timestamp twice:** this version overwrites. If both must be kept, store a list per timestamp, or add a sequence number to the key.
- **Unbounded growth:** add a retention rule (keep N versions, or delete versions older than T).
- **Persistence at scale:** a database table with primary key `(key, ts)` and the query `WHERE key = ? AND ts <= ? ORDER BY ts DESC LIMIT 1` does the same with an index.

### Complexity

- `set` and `get`: O(log n), where n is the number of versions of that key.
- Space: O(total versions).

## Q70. Build an autocomplete data structure that returns suggestions for a prefix.

### Understand the problem

User types `"ca"` → suggest `"car"`, `"card"`, `"care"`, `"cat"`. Clarify:

- How many suggestions? (Top 5 or 10.)
- Ranked how? Alphabetically, or by **popularity** (search count)? Here: by popularity, then alphabetically.
- Size: thousands of words (in memory) or billions of queries (a search engine)?

### Approach: a trie, with the top suggestions cached in each node

A **trie** stores words letter by letter; all words with the same prefix share the same path.

1. **Insert:** walk or create one node per letter; mark the last node as a word end with its weight.
2. **Query:** walk down the prefix letters. If a letter is missing, return nothing.
3. From the prefix node, return the best words below it.

Searching the whole subtree on every keystroke is slow for short prefixes ("a" covers a huge part of the dictionary). The standard speed-up: **each node keeps its own top-k list**, updated on insert. Then a query is just "walk the prefix and read the list".

### Picture

```text
words (weight): car(50) card(20) care(30) cat(80) dog(40)

root
 ├─ c                 top: [cat, car, care]
 │   └─ a             top: [cat, car, care]
 │       ├─ r *car    top: [car, care, card]
 │       │   ├─ d *card
 │       │   └─ e *care
 │       └─ t *cat
 └─ d
     └─ o
         └─ g *dog

query "ca": walk c -> a, read top list -> [cat, car, care]
```

### Solution

```java
public class Autocomplete {
    private static final int K = 5;

    private record Suggestion(String word, long weight) {}
    private static final Comparator<Suggestion> BEST_FIRST =
            Comparator.comparingLong(Suggestion::weight).reversed()
                    .thenComparing(Suggestion::word);

    private static final class Node {
        final Map<Character, Node> children = new HashMap<>();
        final List<Suggestion> top = new ArrayList<>();       // at most K, best first
    }

    private final Node root = new Node();

    public void add(String word, long weight) {
        Suggestion s = new Suggestion(word, weight);
        Node node = root;
        for (char c : word.toCharArray()) {
            node = node.children.computeIfAbsent(c, x -> new Node());
            updateTop(node, s);
        }
    }

    public List<String> suggest(String prefix) {
        Node node = root;
        for (char c : prefix.toCharArray()) {
            node = node.children.get(c);
            if (node == null) return List.of();
        }
        return node.top.stream().map(Suggestion::word).toList();
    }

    private static void updateTop(Node node, Suggestion s) {
        node.top.removeIf(x -> x.word().equals(s.word()));    // weight may have changed
        node.top.add(s);
        node.top.sort(BEST_FIRST);
        if (node.top.size() > K) node.top.remove(node.top.size() - 1);
    }
}
```

### Trade-offs to discuss

| Choice | Benefit | Cost |
|---|---|---|
| Top-k cached per node | Query is O(prefix length) | More memory; updates touch every node on the path |
| DFS the subtree per query | Less memory | Slow for short prefixes |
| Sorted array + binary search for the prefix range | Very compact, cache-friendly | Rebuild needed when words change |

**At search-engine scale:** build the trie (or a sorted prefix table) **offline** from query logs every few minutes or hours, shard it by prefix, put it behind a cache and a CDN, and debounce keystrokes on the client. Popularity updates are batched rather than applied per keystroke. Off-the-shelf options: Elasticsearch/OpenSearch completion suggesters, or Redis sorted sets keyed by prefix.

### Complexity

- `add`: O(L · K log K) for a word of length L.
- `suggest`: O(P + K) for a prefix of length P.
- Space: O(total characters × K) in the worst case.

## Q71. Design a dynamic leaderboard supporting score updates and top-`k` queries. Define how ties are handled.

### Step 1: clarify the requirements

- **Operations:** `addScore(player, delta)` or `setScore(player, score)`, `top(k)`, and often `rank(player)`.
- **Tie rule (state it):** equal scores are ordered by **who reached the score first** (earlier timestamp ranks higher). That is fair in games and contests. An alternative is alphabetical by player ID, which is simpler but arbitrary. Another option is "dense ranking", where equal scores share a rank number.
- **Scale:** one game server with 100,000 players fits in memory. A global game with 100 million players needs Redis or sharding.

### Step 2: approach

- `scores`: player → current entry `(score, reachedAt, player)`.
- `ranking`: a `TreeSet` of entries ordered by score descending, then `reachedAt` ascending, then player ID (to make every entry unique).
- **Update:** remove the old entry, create the new one, insert it. O(log n).
- **top(k):** read the first k entries of the tree. O(k).

### Picture

```text
ranking (best first)                    update: bob +30 at t=7

1. alice  120 (t=2)                     remove (bob, 100, t=3)
2. bob    100 (t=3)                     insert (bob, 130, t=7)
3. carol  100 (t=5)   <- same score as bob, bob got there first
                                        1. bob    130 (t=7)
                                        2. alice  120 (t=2)
                                        3. carol  100 (t=5)
```

### Step 3: solution (single node, in memory)

```java
public class Leaderboard {
    public record Entry(String player, long score, long reachedAt) {}

    private static final Comparator<Entry> ORDER =
            Comparator.comparingLong(Entry::score).reversed()
                    .thenComparingLong(Entry::reachedAt)     // tie: who got there first
                    .thenComparing(Entry::player);           // final tie-break: unique

    private final Map<String, Entry> byPlayer = new HashMap<>();
    private final TreeSet<Entry> ranking = new TreeSet<>(ORDER);
    private long clock;                                      // or a real timestamp

    public synchronized void addScore(String player, long delta) {
        Entry old = byPlayer.get(player);
        long newScore = (old == null ? 0 : old.score()) + delta;
        if (old != null) ranking.remove(old);
        Entry updated = new Entry(player, newScore, ++clock);
        byPlayer.put(player, updated);
        ranking.add(updated);
    }

    public synchronized List<Entry> top(int k) {
        return ranking.stream().limit(k).toList();
    }

    public synchronized OptionalInt rank(String player) {    // 1-based
        Entry e = byPlayer.get(player);
        if (e == null) return OptionalInt.empty();
        return OptionalInt.of(ranking.headSet(e).size() + 1);
    }
}
```

`headSet(e).size()` is O(n) for a `TreeSet` (it counts). For fast `rank()` at scale, use an **order-statistic tree** (a balanced tree that stores subtree sizes) or Redis.

### Step 4: deep dive — at scale with Redis sorted sets

Redis `ZSET` is a skip list, built for exactly this:

| Operation | Redis command | Cost |
|---|---|---|
| Add points | `ZINCRBY board 30 bob` | O(log n) |
| Top 10 | `ZREVRANGE board 0 9 WITHSCORES` | O(log n + k) |
| A player's rank | `ZREVRANK board bob` | O(log n) |

**Ties in Redis:** equal scores are ordered by member name. To make "earlier wins", encode time into the score, for example `score × 10^10 + (MAX_TS - reachedAt)` (keep the result under 2^53 so the double score stays exact).

### Step 5: trade-offs

- **Very large boards:** shard by region or bucket by score range; global top-k = merge each shard's top-k.
- **Hot keys:** a single ZSET on one Redis node can become a bottleneck at very high write rates. Batch updates (aggregate points for a second, then send one `ZINCRBY`).
- **Durability:** Redis is the fast view; the source of truth for scores is a database or event log, so the board can be rebuilt.
- **Periodic boards** (daily, weekly): one key per period (`board:2026-12-08`) with a TTL.

## Q72. Given login and logout timestamps, calculate the maximum number of simultaneously active users.

### Understand the problem

```text
sessions: [1, 5], [2, 6], [4, 8], [7, 9]
at time 4: sessions 1, 2, 3 active -> 3
answer: 3
```

**Define the boundary:** if one user logs out at 5 and another logs in at 5, are both active at 5? Usually **no**: treat a session as `[login, logout)`. So at equal times, process **logout before login**.

### Approach: sweep line over events

1. Turn each session into two events: `(login, +1)` and `(logout, -1)`.
2. Sort events by time; at equal times, put `-1` first.
3. Walk the events, adding to a running counter. The highest value of the counter is the answer.

### Picture

```text
events sorted: (1,+1) (2,+1) (4,+1) (5,-1) (6,-1) (7,+1) (8,-1) (9,-1)

time:    1   2   4   5   6   7   8   9
change: +1  +1  +1  -1  -1  +1  -1  -1
active:  1   2   3   2   1   2   1   0
                 ^ max = 3 (between t=4 and t=5)

timeline:
  user A  [1=========5)
  user B     [2=========6)
  user C           [4==========8)
  user D                    [7=====9)
                   ^^ 3 users here
```

### Solution

```java
public record Session(long login, long logout) {}

public static int maxConcurrent(List<Session> sessions) {
    long[][] events = new long[sessions.size() * 2][];
    int i = 0;
    for (Session s : sessions) {
        events[i++] = new long[] {s.login(), +1};
        events[i++] = new long[] {s.logout(), -1};
    }
    Arrays.sort(events, Comparator.<long[]>comparingLong(e -> e[0])
            .thenComparingLong(e -> e[1]));             // -1 before +1 at the same time
    int active = 0, max = 0;
    for (long[] e : events) {
        active += (int) e[1];
        max = Math.max(max, active);
    }
    return max;
}
```

### Real-data edge cases (a lead should raise these)

- **Missing logout** (user closed the browser): treat the session as ending at last activity + idle timeout, or at the end of the report window.
- **Logout before login** (clock skew, bad data): reject or swap, and log it.
- **The time of the peak:** record the event time whenever `max` increases.
- **Huge data:** if timestamps are minutes in one day, use a "difference array" of 1,440 slots: `diff[login]++`, `diff[logout]--`, then a prefix sum. That is O(n + T) with no sorting. In SQL, the same sweep is a window function over a `UNION ALL` of +1 and -1 events.

### Complexity

- **Time:** O(n log n) for sorting.
- **Space:** O(n) for the events.

## Q73. Maintain rolling event counts over a moving time window while efficiently expiring old events.

### Understand the problem

"How many requests (or errors, or logins) happened in the **last 60 seconds**?", asked at any time, while events keep coming. This drives dashboards, alerting and rate limiting.

Clarify: exact or approximate? How many events per second? One counter or one per key (per user, per endpoint)?

### Approach 1 (exact, low volume): a queue of timestamps

1. `record(t)`: add `t` to the back of a deque.
2. `count(now)`: remove from the front while the front is older than `now - window`, then return the size.

Each event is added once and removed once, so the cost is O(1) amortised. Memory grows with the number of events in the window: at 50,000 events/sec, that is 3 million timestamps for a 60-second window. Too many.

### Approach 2 (bounded memory): ring buffer of time buckets

Split the window into B buckets (for example 60 buckets of 1 second).

1. Each bucket stores `(second, count)`.
2. `record(t)`: find bucket `t % B`. If it holds an **old** second, reset it to `(t, 0)`. Add 1.
3. `count(now)`: add up the buckets whose second is within the window.

Memory is fixed (B buckets) no matter the event rate. The accuracy is one bucket (1 second here).

### Picture

```text
window 5 s, 5 buckets (1 s each)        slot = second % 5

record t=100  slot 0: (100, 1)
record t=100  slot 0: (100, 2)
record t=102  slot 2: (102, 1)
record t=104  slot 4: (104, 1)
record t=105  slot 0 holds 100 (old) -> reset to (105, 1)

slots: [0:(105,1)] [1:empty] [2:(102,1)] [3:empty] [4:(104,1)]

count(now=105): window covers seconds 101..105
                -> 105:1 + 102:1 + 104:1 = 3   (second 100 already expired)
```

### Solution (thread-safe bucket counter)

```java
public class RollingCounter {
    private final int buckets;
    private final long bucketMillis;
    private final long[] bucketStart;     // which time slice each slot currently holds
    private final long[] counts;

    public RollingCounter(Duration window, int buckets) {
        this.buckets = buckets;
        this.bucketMillis = window.toMillis() / buckets;
        this.bucketStart = new long[buckets];
        this.counts = new long[buckets];
        Arrays.fill(bucketStart, Long.MIN_VALUE);
    }

    public synchronized void record(long nowMillis) {
        long slice = nowMillis / bucketMillis;
        int slot = (int) (slice % buckets);
        if (bucketStart[slot] != slice) {     // slot holds an expired slice: reuse it
            bucketStart[slot] = slice;
            counts[slot] = 0;
        }
        counts[slot]++;
    }

    public synchronized long count(long nowMillis) {
        long current = nowMillis / bucketMillis;
        long total = 0;
        for (int i = 0; i < buckets; i++) {
            if (bucketStart[i] > current - buckets) total += counts[i];   // still in window
        }
        return total;
    }
}
```

### Choosing an approach

| Approach | Memory | Accuracy | Use |
|---|---|---|---|
| Timestamp queue | O(events in window) | Exact | Low volume, audit needs |
| Bucket ring | O(B) | Within one bucket | Metrics, rate limits, alerts |
| Sliding-window approximation (two buckets, weighted) | O(1) | Good estimate | Rate limiters (Q48 in Category 8) |

**For many keys** (per user): a map of counters, plus cleanup of idle keys. **Across many servers:** Redis (`INCR` with `EXPIRE` per bucket key, or a sorted set of timestamps), or let **Micrometer/Prometheus** do it: a counter plus `rate(...[1m])` in the query.

### Complexity

- Bucket ring: `record` O(1), `count` O(B), space O(B).

## Q74. Given timestamped request latencies, find the longest interval satisfying an SLA threshold. Define how out-of-order events and gaps affect the result.

### Step 1: define the problem precisely

There is no single correct definition, so **state yours**. A common one:

> "Find the longest time interval in which **every** request had latency ≤ the threshold (for example 300 ms)."

A stricter, more realistic SLA is "**p99** ≤ 300 ms" or "at most 1% of requests above 300 ms". Below is the simple version first, then the percentage version.

**Rules to decide:**

| Situation | Decision (state it) |
|---|---|
| Events arrive out of order | Sort by timestamp first (batch), or buffer with a **watermark** (stream: accept events up to N seconds late, then finalise) |
| Gaps with no requests | A gap longer than G seconds (for example 60 s) **breaks** the interval: "no data" is not "healthy". Shorter gaps are allowed. |
| Where the interval starts and ends | From the first good request to the last good request in the run |

### Step 2: approach for "every request within the threshold"

1. Sort events by timestamp.
2. Walk the events. Keep `runStart` = start of the current healthy run.
3. If an event is **bad** (latency over the threshold), or the gap from the previous event is larger than G, end the current run and start a new one (at the next good event).
4. Track the longest run: `lastGoodTime - runStart`.

### Picture

```text
threshold 300 ms, max gap 60 s

time(s):  0    10   20   30   100  110  120  130  140
latency: 120  200  180  450  150  220  190  210  170
                        BAD  ^ gap 70s > 60 -> also a break

runs:  [0 .. 20]   = 20 s     (ended by the bad request at 30)
       [100 .. 140] = 40 s    (new run after the gap)

longest: 100 -> 140, 40 seconds
```

### Solution

```java
public record Sample(long timeMillis, long latencyMillis) {}
public record Window(long startMillis, long endMillis) {
    public long length() { return endMillis - startMillis; }
}

public static Optional<Window> longestHealthy(List<Sample> input,
                                              long thresholdMillis, long maxGapMillis) {
    List<Sample> samples = new ArrayList<>(input);
    // handles out-of-order input
    samples.sort(Comparator.comparingLong(Sample::timeMillis));
    Window best = null;
    Long runStart = null, lastGood = null;
    for (Sample s : samples) {
        boolean gapTooBig = lastGood != null && s.timeMillis() - lastGood > maxGapMillis;
        boolean bad = s.latencyMillis() > thresholdMillis;
        if (bad || gapTooBig) {
            best = longer(best, runStart, lastGood);
            runStart = null;
            lastGood = null;
        }
        if (!bad) {
            if (runStart == null) runStart = s.timeMillis();
            lastGood = s.timeMillis();
        }
    }
    best = longer(best, runStart, lastGood);
    return Optional.ofNullable(best);
}

private static Window longer(Window best, Long start, Long end) {
    if (start == null) return best;
    Window w = new Window(start, end);
    return (best == null || w.length() > best.length()) ? w : best;
}
```

### Step 3: the percentage SLA ("at most 1% slow") with a sliding window

1. Keep a window `[left, right]` of samples and count the bad ones.
2. Add sample `right`. While `bad > 1% of the window size`, remove samples from the left.
3. Also move `left` forward over any gap larger than G.
4. Track the longest `time[right] - time[left]`.

This is the Q30 sliding-window template: "invalid" means "too many slow requests". It runs in O(n) after sorting.

### Step 4: streaming and production notes

- **Out-of-order stream:** buffer events in a small priority queue and emit them in time order once the **watermark** (latest time - allowed lateness) passes them. Events later than that are counted separately as "late" rather than silently dropped. Kafka Streams and Flink provide this.
- **Huge volumes:** do not keep every sample. Aggregate per second into (count, bad count) or a histogram, then run the same algorithm over the per-second buckets.
- **Report it honestly:** say "longest healthy period with at least N requests", so a 3-request "healthy hour" at 3 a.m. is not misleading.

### Complexity

- **Time:** O(n log n) for sorting, then O(n).
- **Space:** O(n) for the sorted copy (O(1) more if the input is already sorted).

## Q75. Implement a priority-based task scheduler. Define ordering for equal priorities and how you would prevent lower-priority tasks from starving.

### Step 1: clarify and define the rules

- **Order:** higher priority runs first.
- **Equal priority:** **FIFO**: the task submitted first runs first. We use a sequence number, because timestamps can be equal and `PriorityQueue` does **not** keep insertion order for equal elements.
- **Starvation:** if high-priority tasks keep arriving, low-priority ones might never run. Fix it with **aging**: a task's effective priority rises the longer it waits.

### Step 2: approach with aging

Effective priority = `basePriority + waitedTime / agingStep`. A priority-5 task that waits 10 aging steps competes like a priority-15 task.

Because the effective priority changes with time, we cannot just put tasks in a heap once. A clean, constant-cost trick:

- Store a fixed **sort key** when the task is submitted: `key = submitTime - basePriority × agingStep`. A **smaller key runs first.**
- Why it works: comparing effective priorities at any moment gives the same order as comparing these keys, so the key never needs updating. Each priority level is like "a head start of `agingStep` milliseconds". A low-priority task that has waited long enough has a smaller key than a newly arrived high-priority task.
- Ties: the sequence number (FIFO).

### Picture

```text
agingStep = 1000 ms (one priority level = 1 second of waiting)

task  priority  submitted   key = submitted - priority * 1000
A     1         t=0         0 - 1000     = -1000
B     5         t=2000      2000 - 5000  = -3000
C     5         t=2000      -3000  (same key: C came after B -> FIFO)
D     5         t=9000      9000 - 5000  = 4000

run order: B (-3000), C (-3000, seq later), A (-1000), D (4000)

Even though D has priority 5, A (priority 1) has waited 9 s,
which is more than the 4-level head start, so A runs first: no starvation.
```

### Step 3: solution

```java
public class PriorityScheduler implements AutoCloseable {
    private record Job(long key, long seq, Runnable task) {}

    private final PriorityBlockingQueue<Job> queue = new PriorityBlockingQueue<>(64,
            Comparator.comparingLong(Job::key).thenComparingLong(Job::seq));
    private final AtomicLong sequence = new AtomicLong();
    private final long agingStepMillis;
    private final ExecutorService workers;

    public PriorityScheduler(int threads, long agingStepMillis) {
        this.agingStepMillis = agingStepMillis;
        this.workers = Executors.newFixedThreadPool(threads);
        for (int i = 0; i < threads; i++) {
            workers.submit(this::workLoop);
        }
    }

    public void submit(Runnable task, int priority) {
        long now = System.currentTimeMillis();
        long key = now - (long) priority * agingStepMillis;     // smaller = sooner
        queue.put(new Job(key, sequence.incrementAndGet(), task));
    }

    private void workLoop() {
        while (!Thread.currentThread().isInterrupted()) {
            try {
                Job job = queue.take();                         // blocks while empty
                try {
                    job.task().run();
                } catch (RuntimeException e) {
                    // log and continue: one bad task must not kill the worker
                    System.err.println("Task failed: " + e);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();             // exit on shutdown
            }
        }
    }

    @Override
    public void close() {
        workers.shutdownNow();
    }
}
```

### Step 4: deep dive — design choices to discuss

| Topic | Choice and reason |
|---|---|
| Why `PriorityBlockingQueue` | Thread-safe heap; `take()` blocks while it is empty, so no busy-waiting |
| Why a fixed sort key | Aging without re-sorting: O(log n) per submit and per take |
| Why a sequence number | Guarantees FIFO for equal keys; `PriorityQueue` alone is not stable |
| Bounded queue? | `PriorityBlockingQueue` is unbounded: add a size check and reject (or apply back-pressure) when full |
| Failures | Catch per task; add retries with backoff and a dead-letter list for tasks that keep failing |
| Long-running tasks | A worker running a slow low-priority task blocks a thread: keep separate pools per class, or cap task time |

**Other anti-starvation options:** separate queues per priority with **weighted round-robin** (for example 5 high, 2 medium, 1 low per cycle), or a guaranteed minimum share per priority class. These are easier to reason about for SLAs.

### Step 5: at system scale

Across many machines, the same ideas appear in message brokers: separate Kafka topics or RabbitMQ priority queues per class, consumers that read them with weights, and a scheduled "promotion" job that moves old low-priority work up. For delayed or scheduled jobs (run at 9:00), use Quartz or a database table with an index on `run_at`, polled with `SELECT ... FOR UPDATE SKIP LOCKED`.

### Complexity

- `submit` and `take`: O(log n).
- Space: O(n) queued tasks.

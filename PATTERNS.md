# DSA Interview Patterns

This index maps the C++ solutions currently present in this repository to their **primary problem-solving pattern**. Some problems naturally fit more than one pattern; those are cross-listed where useful.

> Classification is based on the implementation in the uploaded repository ZIP. This index does not change or duplicate solution files.

## Two Pointers

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 11 — Container With Most Water | [Open solution](./Arrays/LeetCode/0011-container-with-most-water.cpp) | Opposite-end pointers |
| LeetCode 15 — 3Sum | [Open solution](./Arrays/LeetCode/0015-3sum-equal-to-zero-stored-in-an-array.cpp) | Sorting + two pointers |
| LeetCode 167 — Two Sum II | [Open solution](./Arrays/LeetCode/0167-two-sum-ii-input-array-is-sorted.cpp) | Opposite-end pointers on sorted array |
| LeetCode 125 — Valid Palindrome | [Open solution](./Strings/Leetcode/0125-valid-palindrome-and-ignore-special-character.cpp) | Two pointers, skip non-alphanumeric |
| LeetCode 344 — Reverse String | [Open solution](./Strings/Leetcode/0344-reverse-a-string.cpp) | Swap from both ends |
| LeetCode 1019 — Squares of a Sorted Array (actual LC 977) | [Open solution](./Arrays/LeetCode/1019-squares-of-a-sorted-array.cpp) | Opposite-end pointers; filename number/title discrepancy noted |

## Binary Search

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 35 — Search Insert Position | [Open solution](./Arrays/LeetCode/0035-search-target-element-index-in-sorted-array.cpp) | Binary search |

## Sliding Window — Variable Size

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 209 — Minimum Size Subarray Sum | [Open solution](./Arrays/LeetCode/0209-min-size-subarray-whose-sum-is-equal-or-more-than-target.cpp) | Expand right; shrink while sum meets target |
| LeetCode 3 — Longest Substring Without Repeating Characters | [Open solution](./Strings/Leetcode/0003-longest-substring-without-repeating-characters.cpp) | Variable window + set |
| LeetCode 76 — Minimum Window Substring | [Open solution](./Strings/Leetcode/0076-Minimum-Window-Substring.cpp) | Variable window + frequency map |
| LeetCode 219 — Contains Duplicate II | [Open solution](./Arrays/LeetCode/0219-return-true-when-duplicate-present-in-window.cpp) | Window of last k elements + set |

## Sliding Window — Fixed Size

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 643 — Maximum Average Subarray I | [Open solution](./Arrays/LeetCode/0643-maximum-avg-of-continous-subarray.cpp) | Fixed size k window |
| GeeksForGeeks — Count Distinct Elements in Every Window | [Open solution](./Hashing/GeeksForGeeks/count-distinct-ele-in-every-window-of-k-size.cpp) | Fixed window + frequency map |
| LeetCode 438 — Find All Anagrams in a String | [Open solution](./Strings/Leetcode/0438-find-all-anagrams-in-string-%26-return-starting-idx.cpp) | Fixed window + frequency maps |
| LeetCode 567 — Permutation in String | [Open solution](./Strings/Leetcode/0567-check-str2-is-a-permutation-of-a-str1.cpp) | Fixed window + frequency maps |

## Fast & Slow Pointers

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 141 — Linked List Cycle | [Open solution](./Linked-List/LeetCode/0141-check-cycle-is-present-in-LinkedList.cpp) | Floyd cycle detection |
| LeetCode 142 — Linked List Cycle II | [Open solution](./Linked-List/LeetCode/0142-return-node-where-the-cycle-begins.cpp) | Floyd detection + find entry |

## Hashing / Frequency Counting

| Problem | Solution file | Technique / note |
|---|---|---|
| GeeksForGeeks — Count Distinct Elements in Every Window | [Open solution](./Hashing/GeeksForGeeks/count-distinct-ele-in-every-window-of-k-size.cpp) | unordered_map frequencies; also fixed sliding window |
| LeetCode 3 — Longest Substring Without Repeating Characters | [Open solution](./Strings/Leetcode/0003-longest-substring-without-repeating-characters.cpp) | Set for active-window membership |
| LeetCode 76 — Minimum Window Substring | [Open solution](./Strings/Leetcode/0076-Minimum-Window-Substring.cpp) | Frequency map |
| LeetCode 438 — Find All Anagrams in a String | [Open solution](./Strings/Leetcode/0438-find-all-anagrams-in-string-%26-return-starting-idx.cpp) | Compare frequency maps |
| LeetCode 567 — Permutation in String | [Open solution](./Strings/Leetcode/0567-check-str2-is-a-permutation-of-a-str1.cpp) | Compare frequency maps |

## Array In-Place / Partitioning

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 26 — Remove Duplicates from Sorted Array | [Open solution](./Arrays/LeetCode/0026-remove-duplicates-from-sorted-array.cpp) | Read/write pointer (two-pointer technique) |
| LeetCode 75 — Sort Colors | [Open solution](./Arrays/LeetCode/0075-sort-0%27s-1%27s-2%27s-in-non-decresing-order.cpp) | Dutch National Flag; three pointers |
| LeetCode 283 — Move Zeroes | [Open solution](./Arrays/LeetCode/0283-move-all-zeroes-to-end-maintain-rel-order.cpp) | Read/write pointer; in-place compaction |
| LeetCode 922 — Sort Array By Parity II | [Open solution](./Arrays/LeetCode/0922-Sort-Array-Of-parity-ii-even-odd-exist-at-rspective-idx.cpp) | Index pointers / partition |
| GeeksForGeeks — Sort 0s and 1s | [Open solution](./Arrays/GeeksForGeeks/sort-0%27s-1%27s-in-non-decreasing-order.cpp) | Opposite-end partition pointers |

## Prefix Sum / Running Sum

| Problem | Solution file | Technique / note |
|---|---|---|
| GeeksForGeeks — Equilibrium Index | [Open solution](./Arrays/GeeksForGeeks/equilibrium-index-where-prefix%26suffix-sum-is-equal.cpp) | Total sum + prefix/suffix sums |

## Linear Scan / Counting

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 485 — Max Consecutive Ones | [Open solution](./Arrays/LeetCode/0468-max-no.-of-consecutive-1%27s-in-binary-arr.cpp) | Linear counting; filename LC # differs from title |
| GeeksForGeeks — Second Largest Element | [Open solution](./Arrays/GeeksForGeeks/find-2nd-Largest-element-from-%2Bve-array.cpp) | One-pass tracking |
| LeetCode 26 — Remove Duplicates from Sorted Array | [Open solution](./Arrays/LeetCode/0026-remove-duplicates-from-sorted-array.cpp) | One-pass read/write scan |

## Math / Digit Manipulation

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 7 — Reverse Integer | [Open solution](./Arrays/LeetCode/0007-reverse-int-under-overflow%26underflow.cpp) | Digit extraction + overflow/underflow checks |
| GeeksForGeeks — Check Array Elements are Palindrome Numbers | [Open solution](./Arrays/GeeksForGeeks/check-all-elements-of-array-is-palidrome.cpp) | Per-element digit reversal |
| LeetCode 268 — Missing Number | [Open solution](./Arrays/LeetCode/0268-print-one-missing-number-from-array.cpp) | Sum formula |

## Tree DFS / Recursion

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 104 — Maximum Depth of Binary Tree | [Open solution](./Binary-Tree/LeetCode/0104-maximum-depth-of-binary-tree.cpp) | Recursive DFS |

## Constructive Algorithm / Grid Construction

| Problem | Solution file | Technique / note |
|---|---|---|
| LeetCode 3963 — Create Grid with Exactly One Path | [Open solution](./Strings/Leetcode/3963-create-grid-with-exactly-one-path.cpp) | Constructive grid design |

## Notes on filenames / problem IDs

A few filenames in the repository appear to use a problem number that may not match the standard LeetCode problem ID/title. Please verify these before renaming:
- `1019-squares-of-a-sorted-array.cpp` contains the **Squares of a Sorted Array** solution (standard LeetCode ID is 977).
- `0468-max-no.-of-consecutive-1's-in-binary-arr.cpp` contains **Max Consecutive Ones** (standard LeetCode ID is 485).
- `3963-create-grid-with-exactly-one-path.cpp` was grouped as constructive grid construction based on its implementation.

## How to maintain this index

- Keep solution files in their existing topic folders.
- Add a problem to its primary pattern when you solve it.
- Cross-list it under a secondary pattern only when that technique is genuinely used in the code.
- Do not duplicate source files just to organize by pattern.

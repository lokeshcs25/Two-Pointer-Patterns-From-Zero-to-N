# Two Pointer Patterns — From 0 to N

> A curated, structured guide to mastering the **Two Pointer** technique — from absolute basics to advanced competitive-level problems.  
> Every pattern has a concept explanation, visual intuition, JavaScript template, and hand-picked LeetCode problems.

---

## 📌 Table of Contents

| # | Pattern | Difficulty |
|---|---------|------------|
| 1 | [Opposite Direction Pointers (Left & Right)](#1-opposite-direction-pointers-left--right) | 🟢 Beginner |
| 2 | [Same Direction Pointers (Fast & Slow)](#2-same-direction-pointers-fast--slow) | 🟢 Beginner |
| 3 | [Two Pointers on Sorted Array](#3-two-pointers-on-sorted-array) | 🟢 Beginner |
| 4 | [Two Sum Variants](#4-two-sum-variants) | 🟡 Intermediate |
| 5 | [Three Pointers / Three Sum](#5-three-pointers--three-sum) | 🟡 Intermediate |
| 6 | [Two Pointers on Strings](#6-two-pointers-on-strings) | 🟡 Intermediate |
| 7 | [Partition / Dutch National Flag](#7-partition--dutch-national-flag) | 🟡 Intermediate |
| 8 | [Two Pointers with Auxiliary Data Structure](#8-two-pointers-with-auxiliary-data-structure) | 🟠 Advanced |
| 9 | [Two Pointers on Linked List](#9-two-pointers-on-linked-list) | 🟠 Advanced |
| 10 | [Two Pointers + Binary Search](#10-two-pointers--binary-search) | 🟠 Advanced |
| 11 | [Two Pointers on 2D Matrix](#11-two-pointers-on-2d-matrix) | 🔴 Hard |
| 12 | [Multi-Pointer / k-Sum Generalization](#12-multi-pointer--k-sum-generalization) | 🔴 Hard |

---

## 🧠 Core Intuition

Two Pointers is an optimization that replaces a brute-force O(n²) nested loop with two index variables that **move toward each other or in the same direction**, each element visited at most once.

```
Brute Force:  O(n²)
Two Pointers: O(n) or O(n log n) with sorting
```

**When to use it:**
- Problem involves a **sorted array or can be sorted**
- Finding **pairs, triplets, or subarrays** that satisfy a condition
- **In-place modification** of an array (remove, partition, rearrange)
- Problems on **linked lists** (cycle detection, middle, nth from end)
- Keywords: *"pair with sum"*, *"reverse"*, *"palindrome"*, *"remove duplicates"*, *"sort colors"*, *"container with most water"*

---

## 1. Opposite Direction Pointers (Left & Right)

### 🔑 Concept
Place one pointer at the **start** (`left = 0`) and one at the **end** (`right = n-1`). Move them **toward each other** based on some condition until they meet. This is the most classic two-pointer setup.

### 📐 Visual
```
Find if array has a pair that sums to target = 9
arr = [1, 2, 4, 6, 8, 9]  (sorted)
       L                R   → sum = 10 > 9, move R left
       L            R       → sum = 9  = 9 ✅ found!
```

### 🧩 Template
```javascript
function twoSumSorted(arr, target) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        const sum = arr[left] + arr[right];

        if (sum === target) return [left, right];   // found!
        else if (sum < target) left++;              // need bigger sum
        else right--;                               // need smaller sum
    }

    return [-1, -1];   // not found
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II - Input Array Is Sorted | 🟡 Medium |
| [125](https://leetcode.com/problems/valid-palindrome/) | Valid Palindrome | 🟢 Easy |
| [344](https://leetcode.com/problems/reverse-string/) | Reverse String | 🟢 Easy |
| [11](https://leetcode.com/problems/container-with-most-water/) | Container With Most Water | 🟡 Medium |
| [42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water | 🔴 Hard |
| [977](https://leetcode.com/problems/squares-of-a-sorted-array/) | Squares of a Sorted Array | 🟢 Easy |

---

## 2. Same Direction Pointers (Fast & Slow)

### 🔑 Concept
Both pointers start at the **same end** and move in the **same direction** but at **different speeds** or conditions. The slow pointer marks a "result boundary" while the fast pointer scans ahead.

### 📐 Visual
```
Remove duplicates from [1, 1, 2, 3, 3, 4]
slow = 0, fast scans ahead

fast →  1  1  2  3  3  4
slow ↓
[1, _, 2, 3, _, 4]   slow writes only unique values
```

### 🧩 Template
```javascript
function removeDuplicates(arr) {
    if (arr.length === 0) return 0;

    let slow = 0;   // marks position of last unique element

    for (let fast = 1; fast < arr.length; fast++) {
        if (arr[fast] !== arr[slow]) {   // found a new unique element
            slow++;
            arr[slow] = arr[fast];       // write it to the slow position
        }
    }

    return slow + 1;   // length of deduplicated array
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Remove Duplicates from Sorted Array | 🟢 Easy |
| [27](https://leetcode.com/problems/remove-element/) | Remove Element | 🟢 Easy |
| [80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) | Remove Duplicates from Sorted Array II | 🟡 Medium |
| [283](https://leetcode.com/problems/move-zeroes/) | Move Zeroes | 🟢 Easy |
| [75](https://leetcode.com/problems/sort-colors/) | Sort Colors | 🟡 Medium |
| [1089](https://leetcode.com/problems/duplicate-zeros/) | Duplicate Zeros | 🟢 Easy |

---

## 3. Two Pointers on Sorted Array

### 🔑 Concept
Sorting first unlocks the two-pointer technique for problems where order doesn't matter in the original input. After sorting, the **monotonic property** (values increase left to right) lets you make smart decisions about which pointer to move.

### 📐 Visual
```
Find closest sum to target in sorted array
arr = [-3, -1, 0, 2, 4, 7],  target = 3

L=-3, R=7  → sum=4, diff=1  (closer than nothing)
L=-3, R=4  → sum=1, diff=2
L=-1, R=4  → sum=3, diff=0  ✅ exact match
```

### 🧩 Template
```javascript
function closestSum(arr, target) {
    arr.sort((a, b) => a - b);
    let left = 0, right = arr.length - 1;
    let closest = Infinity;

    while (left < right) {
        const sum = arr[left] + arr[right];

        if (Math.abs(sum - target) < Math.abs(closest - target)) {
            closest = sum;
        }

        if (sum < target) left++;
        else if (sum > target) right--;
        else return sum;   // exact match
    }

    return closest;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [16](https://leetcode.com/problems/3sum-closest/) | 3Sum Closest | 🟡 Medium |
| [881](https://leetcode.com/problems/boats-to-save-people/) | Boats to Save People | 🟡 Medium |
| [1877](https://leetcode.com/problems/minimize-maximum-pair-sum-in-array/) | Minimize Maximum Pair Sum in Array | 🟡 Medium |
| [2824](https://leetcode.com/problems/count-pairs-whose-sum-is-less-than-target/) | Count Pairs Whose Sum is Less Than Target | 🟢 Easy |
| [2486](https://leetcode.com/problems/append-characters-to-string-to-make-subsequence/) | Append Characters to String to Make Subsequence | 🟡 Medium |

---

## 4. Two Sum Variants

### 🔑 Concept
The classic Two Sum family. On **unsorted** arrays, use a HashMap for O(n). On **sorted** arrays, use two pointers for O(n) with O(1) space. Knowing when to use which is key.

```
Unsorted → HashMap   O(n) time, O(n) space
Sorted   → Two Pointers  O(n) time, O(1) space
```

### 🧩 Template
```javascript
// Unsorted array — HashMap approach
function twoSumUnsorted(nums, target) {
    const seen = new Map();   // value → index

    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i];

        if (seen.has(complement)) {
            return [seen.get(complement), i];
        }

        seen.set(nums[i], i);
    }

    return [];
}

// Sorted array — Two pointer approach
function twoSumSorted(nums, target) {
    let left = 0, right = nums.length - 1;

    while (left < right) {
        const sum = nums[left] + nums[right];
        if (sum === target) return [left + 1, right + 1];
        else if (sum < target) left++;
        else right--;
    }

    return [];
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [1](https://leetcode.com/problems/two-sum/) | Two Sum | 🟢 Easy |
| [167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II - Input Array Is Sorted | 🟡 Medium |
| [170](https://leetcode.com/problems/two-sum-iii-data-structure-design/) | Two Sum III - Data Structure Design | 🟢 Easy |
| [653](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/) | Two Sum IV - Input is a BST | 🟢 Easy |
| [1099](https://leetcode.com/problems/two-sum-less-than-k/) | Two Sum Less Than K | 🟢 Easy |
| [2006](https://leetcode.com/problems/count-number-of-pairs-with-absolute-difference-k/) | Count Pairs With Absolute Difference K | 🟢 Easy |

---

## 5. Three Pointers / Three Sum

### 🔑 Concept
Fix one element with an outer loop, then run a **two-pointer search** on the remaining subarray. Sort first. This reduces O(n³) brute force to **O(n²)**. The key challenge is skipping duplicates carefully.

### 📐 Visual
```
arr = [-4, -1, -1, 0, 1, 2],  target sum = 0

Fix i=-4:  L=-1, R=2  → sum=-3, move L right
Fix i=-1:  L=-1, R=2  → sum=0 ✅  skip duplicates → L=0, R=1 → sum=0 ✅
Fix i=0:   L=1,  R=2  → sum=3, move R left  → no match
```

### 🧩 Template
```javascript
function threeSum(nums) {
    nums.sort((a, b) => a - b);
    const result = [];

    for (let i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] === nums[i - 1]) continue;   // skip duplicates

        let left = i + 1, right = nums.length - 1;

        while (left < right) {
            const sum = nums[i] + nums[left] + nums[right];

            if (sum === 0) {
                result.push([nums[i], nums[left], nums[right]]);
                while (left < right && nums[left] === nums[left + 1]) left++;    // skip dupes
                while (left < right && nums[right] === nums[right - 1]) right--; // skip dupes
                left++;
                right--;
            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }

    return result;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [15](https://leetcode.com/problems/3sum/) | 3Sum | 🟡 Medium |
| [16](https://leetcode.com/problems/3sum-closest/) | 3Sum Closest | 🟡 Medium |
| [259](https://leetcode.com/problems/3sum-smaller/) | 3Sum Smaller | 🟡 Medium |
| [923](https://leetcode.com/problems/3sum-with-multiplicity/) | 3Sum With Multiplicity | 🟡 Medium |
| [18](https://leetcode.com/problems/4sum/) | 4Sum | 🟡 Medium |
| [2367](https://leetcode.com/problems/number-of-arithmetic-triplets/) | Number of Arithmetic Triplets | 🟢 Easy |

---

## 6. Two Pointers on Strings

### 🔑 Concept
Two pointers work naturally on strings for **palindrome checks**, **subsequence matching**, and **in-place string manipulation**. One pointer may scan the original string while the other builds or validates output.

### 📐 Visual
```
Is "racecar" a palindrome?
 r  a  c  e  c  a  r
 L                 R  → r == r ✅, move inward
    L           R     → a == a ✅, move inward
       L     R        → c == c ✅, move inward
          L=R         → single char, palindrome! ✅
```

### 🧩 Template
```javascript
// Palindrome check (ignoring non-alphanumeric)
function isPalindrome(s) {
    let left = 0, right = s.length - 1;

    while (left < right) {
        while (left < right && !isAlphanumeric(s[left])) left++;
        while (left < right && !isAlphanumeric(s[right])) right--;

        if (s[left].toLowerCase() !== s[right].toLowerCase()) return false;

        left++;
        right--;
    }

    return true;
}

function isAlphanumeric(c) {
    return /[a-zA-Z0-9]/.test(c);
}

// Subsequence check
function isSubsequence(s, t) {
    let i = 0, j = 0;

    while (i < s.length && j < t.length) {
        if (s[i] === t[j]) i++;   // match: advance s pointer
        j++;                       // always advance t pointer
    }

    return i === s.length;   // all of s was matched
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [125](https://leetcode.com/problems/valid-palindrome/) | Valid Palindrome | 🟢 Easy |
| [392](https://leetcode.com/problems/is-subsequence/) | Is Subsequence | 🟢 Easy |
| [680](https://leetcode.com/problems/valid-palindrome-ii/) | Valid Palindrome II | 🟢 Easy |
| [844](https://leetcode.com/problems/backspace-string-compare/) | Backspace String Compare | 🟢 Easy |
| [828](https://leetcode.com/problems/count-unique-characters-of-all-substrings-of-a-given-string/) | Count Unique Characters of All Substrings | 🔴 Hard |
| [2337](https://leetcode.com/problems/move-pieces-to-obtain-a-string/) | Move Pieces to Obtain a String | 🟡 Medium |

---

## 7. Partition / Dutch National Flag

### 🔑 Concept
Use **two or three pointers** to partition an array in-place around a pivot. The famous **Dutch National Flag** algorithm by Dijkstra uses three pointers (`low`, `mid`, `high`) to sort an array of three distinct values in a single pass.

### 📐 Visual
```
Sort [2,0,1,2,1,0] in-place (0s, 1s, 2s)

low=0, mid=0, high=5

mid=2 → swap with high → [0,0,1,2,1,2], high--
mid=0 → swap with low  → already done, low++, mid++
mid=1 → mid++
mid=2 → swap with high → [0,0,1,1,2,2], done ✅
```

### 🧩 Template
```javascript
// Dutch National Flag — sort array of 0s, 1s, 2s
function sortColors(nums) {
    let low = 0;
    let mid = 0;
    let high = nums.length - 1;

    while (mid <= high) {
        if (nums[mid] === 0) {
            [nums[low], nums[mid]] = [nums[mid], nums[low]];  // swap
            low++;
            mid++;
        } else if (nums[mid] === 1) {
            mid++;                                              // already in place
        } else {
            [nums[mid], nums[high]] = [nums[high], nums[mid]]; // swap
            high--;                                             // don't advance mid!
        }
    }
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [75](https://leetcode.com/problems/sort-colors/) | Sort Colors | 🟡 Medium |
| [86](https://leetcode.com/problems/partition-list/) | Partition List | 🟡 Medium |
| [905](https://leetcode.com/problems/sort-array-by-parity/) | Sort Array By Parity | 🟢 Easy |
| [922](https://leetcode.com/problems/sort-array-by-parity-ii/) | Sort Array By Parity II | 🟢 Easy |
| [2149](https://leetcode.com/problems/rearrange-array-elements-by-sign/) | Rearrange Array Elements by Sign | 🟡 Medium |
| [1652](https://leetcode.com/problems/defuse-the-bomb/) | Defuse the Bomb | 🟢 Easy |

---

## 8. Two Pointers with Auxiliary Data Structure

### 🔑 Concept
Combine two pointers with a **HashMap, Set, or Stack** to track additional state — frequencies, positions, or previously seen values — while the pointers traverse the array.

### 🧩 Template
```javascript
// Longest subarray with at most 2 distinct values
function lengthOfLongestSubstringTwoDistinct(s) {
    const freq = new Map();
    let left = 0, result = 0;

    for (let right = 0; right < s.length; right++) {
        freq.set(s[right], (freq.get(s[right]) || 0) + 1);

        while (freq.size > 2) {                          // too many distinct
            freq.set(s[left], freq.get(s[left]) - 1);
            if (freq.get(s[left]) === 0) freq.delete(s[left]);
            left++;
        }

        result = Math.max(result, right - left + 1);
    }

    return result;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [560](https://leetcode.com/problems/subarray-sum-equals-k/) | Subarray Sum Equals K | 🟡 Medium |
| [1695](https://leetcode.com/problems/maximum-erasure-value/) | Maximum Erasure Value | 🟡 Medium |
| [532](https://leetcode.com/problems/k-diff-pairs-in-an-array/) | K-diff Pairs in an Array | 🟡 Medium |
| [2563](https://leetcode.com/problems/count-the-number-of-fair-pairs/) | Count the Number of Fair Pairs | 🟡 Medium |
| [1679](https://leetcode.com/problems/max-number-of-k-sum-pairs/) | Max Number of K-Sum Pairs | 🟡 Medium |
| [454](https://leetcode.com/problems/4sum-ii/) | 4Sum II | 🟡 Medium |

---

## 9. Two Pointers on Linked List

### 🔑 Concept
Linked lists have no index access, so two pointers solve problems elegantly by controlling **speed** (fast moves 2 steps, slow moves 1) or **offset** (fast starts k steps ahead). No extra space needed.

### 📐 Visual
```
Detect cycle — Floyd's Algorithm
slow: 1 → 2 → 3 → ...
fast: 1 → 3 → 5 → ...

If there's a cycle, fast will eventually lap slow and they'll meet ✅
If no cycle, fast reaches null first ✅
```

### 🧩 Template
```javascript
// Cycle detection — Floyd's algorithm
function hasCycle(head) {
    let slow = head, fast = head;

    while (fast !== null && fast.next !== null) {
        slow = slow.next;           // move 1 step
        fast = fast.next.next;      // move 2 steps

        if (slow === fast) return true;   // cycle detected!
    }

    return false;
}

// Find middle of linked list
function findMiddle(head) {
    let slow = head, fast = head;

    while (fast !== null && fast.next !== null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    return slow;   // slow is at the middle
}

// Remove Nth node from end
function removeNthFromEnd(head, n) {
    const dummy = { val: 0, next: head };
    let fast = dummy, slow = dummy;

    for (let i = 0; i <= n; i++) fast = fast.next;   // fast is n+1 ahead

    while (fast !== null) {
        fast = fast.next;
        slow = slow.next;
    }

    slow.next = slow.next.next;   // skip the nth node
    return dummy.next;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [141](https://leetcode.com/problems/linked-list-cycle/) | Linked List Cycle | 🟢 Easy |
| [142](https://leetcode.com/problems/linked-list-cycle-ii/) | Linked List Cycle II | 🟡 Medium |
| [876](https://leetcode.com/problems/middle-of-the-linked-list/) | Middle of the Linked List | 🟢 Easy |
| [19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Remove Nth Node From End of List | 🟡 Medium |
| [234](https://leetcode.com/problems/palindrome-linked-list/) | Palindrome Linked List | 🟢 Easy |
| [160](https://leetcode.com/problems/intersection-of-two-linked-lists/) | Intersection of Two Linked Lists | 🟢 Easy |
| [287](https://leetcode.com/problems/find-the-duplicate-number/) | Find the Duplicate Number | 🟡 Medium |

---

## 10. Two Pointers + Binary Search

### 🔑 Concept
When the answer is **monotonic** or the search space is large, combine two pointers with binary search. One common pattern: fix one pointer, binary search for the optimal second pointer position.

### 🧩 Template
```javascript
// Count pairs with sum < target in sorted array
function countPairs(nums, target) {
    nums.sort((a, b) => a - b);
    let count = 0;
    let left = 0, right = nums.length - 1;

    while (left < right) {
        if (nums[left] + nums[right] < target) {
            count += right - left;   // all pairs (left, left+1...right) are valid
            left++;
        } else {
            right--;
        }
    }

    return count;
}

// Binary search on sorted array + two pointers
function twoSumBinarySearch(arr, target) {
    for (let i = 0; i < arr.length; i++) {
        const complement = target - arr[i];
        let lo = i + 1, hi = arr.length - 1;

        while (lo <= hi) {
            const mid = Math.floor((lo + hi) / 2);
            if (arr[mid] === complement) return [i, mid];
            else if (arr[mid] < complement) lo = mid + 1;
            else hi = mid - 1;
        }
    }

    return [];
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [633](https://leetcode.com/problems/sum-of-square-numbers/) | Sum of Square Numbers | 🟡 Medium |
| [1498](https://leetcode.com/problems/number-of-subsequences-that-satisfy-the-given-sum-condition/) | Number of Subsequences That Satisfy the Given Sum Condition | 🟡 Medium |
| [2300](https://leetcode.com/problems/successful-pairs-of-spells-and-potions/) | Successful Pairs of Spells and Potions | 🟡 Medium |
| [2824](https://leetcode.com/problems/count-pairs-whose-sum-is-less-than-target/) | Count Pairs Whose Sum is Less Than Target | 🟢 Easy |
| [1855](https://leetcode.com/problems/maximum-distance-between-a-pair-of-values/) | Maximum Distance Between a Pair of Values | 🟡 Medium |

---

## 11. Two Pointers on 2D Matrix

### 🔑 Concept
In sorted matrices, you can use two-pointer style navigation by **starting at a corner** (top-right or bottom-left). Moving left decreases the value, moving down increases it — eliminating a row or column at each step.

### 📐 Visual
```
Search target = 7 in sorted matrix:
[ 1,  4,  7, 11]
[ 8, 12, 17, 19]   Start at top-right corner (row=0, col=3)
[20, 22, 30, 40]

val=11 > 7 → move left (col--)
val=7  = 7 → found! ✅
```

### 🧩 Template
```javascript
// Search in row-wise and column-wise sorted matrix
function searchMatrix(matrix, target) {
    let row = 0;
    let col = matrix[0].length - 1;   // start top-right

    while (row < matrix.length && col >= 0) {
        const val = matrix[row][col];

        if (val === target) return true;
        else if (val > target) col--;   // too big, go left
        else row++;                     // too small, go down
    }

    return false;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [240](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Search a 2D Matrix II | 🟡 Medium |
| [74](https://leetcode.com/problems/search-a-2d-matrix/) | Search a 2D Matrix | 🟡 Medium |
| [2033](https://leetcode.com/problems/minimum-operations-to-make-a-uni-value-grid/) | Minimum Operations to Make a Uni-Value Grid | 🟡 Medium |
| [1351](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/) | Count Negative Numbers in a Sorted Matrix | 🟢 Easy |
| [378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | Kth Smallest Element in a Sorted Matrix | 🟡 Medium |

---

## 12. Multi-Pointer / k-Sum Generalization

### 🔑 Concept
Generalize Two Sum / Three Sum to **k-Sum** recursively. Fix (k-2) elements with nested loops, then solve the innermost 2-Sum with two pointers. Time complexity: **O(n^(k-1))**.

### 🧩 Template
```javascript
function kSum(nums, target, k) {
    nums.sort((a, b) => a - b);
    return kSumHelper(nums, target, k, 0);
}

function kSumHelper(nums, target, k, start) {
    const result = [];

    if (k === 2) {
        // Base case: two pointer
        let left = start, right = nums.length - 1;
        while (left < right) {
            const sum = nums[left] + nums[right];
            if (sum === target) {
                result.push([nums[left], nums[right]]);
                while (left < right && nums[left] === nums[left + 1]) left++;
                while (left < right && nums[right] === nums[right - 1]) right--;
                left++; right--;
            } else if (sum < target) left++;
            else right--;
        }
        return result;
    }

    // Recursive case: fix one element, recurse on k-1
    for (let i = start; i < nums.length - k + 1; i++) {
        if (i > start && nums[i] === nums[i - 1]) continue;   // skip duplicates
        const subResults = kSumHelper(nums, target - nums[i], k - 1, i + 1);
        for (const sub of subResults) result.push([nums[i], ...sub]);
    }

    return result;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [18](https://leetcode.com/problems/4sum/) | 4Sum | 🟡 Medium |
| [454](https://leetcode.com/problems/4sum-ii/) | 4Sum II | 🟡 Medium |
| [15](https://leetcode.com/problems/3sum/) | 3Sum | 🟡 Medium |
| [2552](https://leetcode.com/problems/count-increasing-quadruplets/) | Count Increasing Quadruplets | 🔴 Hard |
| [1460](https://leetcode.com/problems/make-two-arrays-equal-by-reversing-subarrays/) | Make Two Arrays Equal by Reversing Subarrays | 🟢 Easy |

---

## 🗺️ Pattern Decision Tree

```
Is input a LINKED LIST?
└── YES → Pattern 9: Fast & Slow pointers on linked list

Is input a 2D MATRIX (sorted)?
└── YES → Pattern 11: Start at corner, navigate by comparison

Is problem about PAIRS / TRIPLETS summing to target?
├── 2 numbers → Pattern 4: Two Sum variants
├── 3 numbers → Pattern 5: Three Sum (fix + two pointer)
└── k numbers → Pattern 12: k-Sum generalization

Is it an IN-PLACE rearrangement / partition?
└── YES → Pattern 7: Dutch National Flag / Partition

Is input a STRING?
├── Palindrome / Reverse → Pattern 1: Opposite pointers
└── Subsequence / matching → Pattern 6: Two pointers on strings

Is array SORTED (or can be sorted)?
├── Find pair with condition → Pattern 1 or 3
└── Combined with binary search → Pattern 10

Is there a FAST and SLOW element scan?
└── YES → Pattern 2: Same direction (remove duplicates, move zeroes)

Need extra tracking (freq, seen values)?
└── YES → Pattern 8: Two pointers + auxiliary data structure
```

---

## ⚡ Quick Complexity Reference

| Pattern | Time | Space |
|---------|------|-------|
| Opposite Direction Pointers | O(n) | O(1) |
| Same Direction (Fast & Slow) | O(n) | O(1) |
| Two Pointers on Sorted Array | O(n log n) | O(1) |
| Two Sum Variants | O(n) / O(n log n) | O(n) / O(1) |
| Three Sum | O(n²) | O(1) |
| Two Pointers on Strings | O(n) | O(1) |
| Dutch National Flag | O(n) | O(1) |
| Two Pointers + HashMap | O(n) | O(n) |
| Linked List (Fast & Slow) | O(n) | O(1) |
| Two Pointers + Binary Search | O(n log n) | O(1) |
| 2D Matrix Pointer | O(n + m) | O(1) |
| k-Sum Generalization | O(n^(k-1)) | O(k) |

---

## 🏆 Curated Must-Solve List (Top 25)

These 25 problems cover every pattern and are most frequently asked in interviews:

| # | Problem | Pattern | Company Tags |
|---|---------|---------|--------------|
| [1](https://leetcode.com/problems/two-sum/) | Two Sum | Two Sum | Google, Amazon, Meta |
| [11](https://leetcode.com/problems/container-with-most-water/) | Container With Most Water | Opposite Pointers | Amazon, Google |
| [15](https://leetcode.com/problems/3sum/) | 3Sum | Three Sum | Amazon, Meta, Microsoft |
| [16](https://leetcode.com/problems/3sum-closest/) | 3Sum Closest | Three Sum | Amazon |
| [18](https://leetcode.com/problems/4sum/) | 4Sum | k-Sum | Adobe, Amazon |
| [19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Remove Nth Node From End of List | Linked List | Meta, Microsoft |
| [26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Remove Duplicates from Sorted Array | Fast & Slow | Amazon, Apple |
| [42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water | Opposite Pointers | Google, Amazon, Meta |
| [75](https://leetcode.com/problems/sort-colors/) | Sort Colors | Dutch National Flag | Microsoft, Amazon |
| [125](https://leetcode.com/problems/valid-palindrome/) | Valid Palindrome | Strings | Meta, Microsoft |
| [141](https://leetcode.com/problems/linked-list-cycle/) | Linked List Cycle | Linked List | Amazon, Meta |
| [142](https://leetcode.com/problems/linked-list-cycle-ii/) | Linked List Cycle II | Linked List | Amazon, Google |
| [160](https://leetcode.com/problems/intersection-of-two-linked-lists/) | Intersection of Two Linked Lists | Linked List | Meta, Amazon |
| [167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II | Sorted Array | Amazon |
| [234](https://leetcode.com/problems/palindrome-linked-list/) | Palindrome Linked List | Linked List | Meta, Amazon |
| [240](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Search a 2D Matrix II | 2D Matrix | Google, Amazon |
| [283](https://leetcode.com/problems/move-zeroes/) | Move Zeroes | Fast & Slow | Meta, Bloomberg |
| [287](https://leetcode.com/problems/find-the-duplicate-number/) | Find the Duplicate Number | Linked List | Google, Amazon |
| [344](https://leetcode.com/problems/reverse-string/) | Reverse String | Opposite Pointers | Meta, Amazon |
| [392](https://leetcode.com/problems/is-subsequence/) | Is Subsequence | Strings | Google, Uber |
| [680](https://leetcode.com/problems/valid-palindrome-ii/) | Valid Palindrome II | Strings | Meta, Google |
| [876](https://leetcode.com/problems/middle-of-the-linked-list/) | Middle of the Linked List | Linked List | Amazon, Adobe |
| [881](https://leetcode.com/problems/boats-to-save-people/) | Boats to Save People | Sorted Array | Google |
| [977](https://leetcode.com/problems/squares-of-a-sorted-array/) | Squares of a Sorted Array | Opposite Pointers | Google, Amazon |
| [1498](https://leetcode.com/problems/number-of-subsequences-that-satisfy-the-given-sum-condition/) | Number of Subsequences That Satisfy the Given Sum Condition | Binary Search | Google |

---

## 📅 Study Plan

| Week | Focus | Patterns |
|------|-------|----------|
| Week 1 | Foundation — arrays & basics | Patterns 1, 2, 3 |
| Week 2 | Sum problems — pairs & triplets | Patterns 4, 5 |
| Week 3 | Strings & partitioning | Patterns 6, 7 |
| Week 4 | Linked lists — fast & slow | Pattern 9 |
| Week 5 | Advanced combinations | Patterns 8, 10 |
| Week 6 | Hard problems & generalization | Patterns 11, 12 |
| Week 7 | Mock interviews | Top 25 Must-Solve List |

---

## 🔗 Related Repos

> Build your complete DSA pattern library:

- 🪟 [Sliding Window Patterns](https://github.com/lokeshcs25/Sliding-Window-Patterns-From-One-to-N/tree/main) — Fixed, variable, deque-based windows
- 👉👈 **Two Pointer Patterns** ← You are here
- 🔍 Binary Search Patterns — *Coming soon*
- 🌳 Tree Traversal Patterns — *Coming soon*
- 📊 Dynamic Programming Patterns — *Coming soon*

---


## ⭐ Star this repo if it helped you!

> Part of a complete DSA patterns series. Master one pattern at a time. Good luck! 🚀

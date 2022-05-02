Data structure and algorithm

______________________

# Array
- [product-of-array-except-self](https://leetcode.com/problems/product-of-array-except-self/)
- [maximum-subarray](https://leetcode.com/problems/maximum-subarray/)
- [maximum-product-subarray](https://leetcode.com/problems/maximum-product-subarray/)
- [insert-interval](https://leetcode.com/problems/insert-interval/)
- [merge-intervals](https://leetcode.com/problems/merge-intervals/)
- [meeting-rooms](https://leetcode.com/problems/meeting-rooms/)


# Heaps
- [meeting-rooms-ii](https://leetcode.com/problems/meeting-rooms-ii/)
- [merge-k-sorted-lists](https://leetcode.com/problems/merge-k-sorted-lists/)
- [top-k-frequent-elements](https://leetcode.com/problems/top-k-frequent-elements/)
- [find-median-from-data-stream](https://leetcode.com/problems/find-median-from-data-stream/)

# Strings
- [valid-anagram](https://leetcode.com/problems/valid-anagram/)
- [group-anagrams](https://leetcode.com/problems/group-anagrams/)
- [valid-palindrome](https://leetcode.com/problems/valid-palindrome/)
- [longest-palindromic-substring](https://leetcode.com/problems/longest-palindromic-substring/)
- [palindromic-substrings](https://leetcode.com/problems/palindromic-substrings/)
- [encode-and-decode-strings](https://leetcode.com/problems/encode-and-decode-strings/)

# Greedy Algorithms
- [jump-game](https://leetcode.com/problems/jump-game/)
- [non-overlapping-intervals](https://leetcode.com/problems/non-overlapping-intervals/)

# Trees
- [maximum-depth-of-binary-tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
- [same-tree](https://leetcode.com/problems/same-tree/)
- [invert-binary-tree](https://leetcode.com/problems/invert-binary-tree/)
- [binary-tree-maximum-path-sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)
- [binary-tree-level-order-traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)
- [serialize-and-deserialize-binary-tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)
- [psubtree-of-another-tree](https://leetcode.com/problems/subtree-of-another-tree/)
- [subtree-of-another-tree](https://leetcode.com/problems/subtree-of-another-tree/)
- [construct-binary-tree-from-preorder-and-inorder-traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)
- [validate-binary-search-tree](https://leetcode.com/problems/validate-binary-search-tree/)
- [kth-smallest-element-in-a-bst](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)
- [lowest-common-ancestor-of-a-binary-search-tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)

# Search
- [implement-trie-prefix-tree](https://leetcode.com/problems/implement-trie-prefix-tree/)
- [design-add-and-search-words-data-structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/)

# Recursion
- [word-search-ii](https://leetcode.com/problems/word-search-ii/)

# Sorting
f

# Stacks
- [valid-parentheses](https://leetcode.com/problems/valid-parentheses/)

# Hash tables
- [two-sum](https://leetcode.com/problems/two-sum/)
- [contains-duplicate](https://leetcode.com/problems/contains-duplicate/)
- [longest-consecutive-sequence](https://leetcode.com/problems/longest-consecutive-sequence/)

# Queues
f

# Graphs
- [clone-graph](https://leetcode.com/problems/clone-graph/)
- [course-schedule](https://leetcode.com/problems/course-schedule/) Topology Sort
- [pacific-atlantic-water-flow](https://leetcode.com/problems/pacific-atlantic-water-flow/)
- [number-of-islands](https://leetcode.com/problems/number-of-islands/)
- [alien-dictionary](https://leetcode.com/problems/alien-dictionary/)
- [graph-valid-tree](https://leetcode.com/problems/graph-valid-tree/)  Disjoint Set Union Find or Topology Sort
- [number-of-connected-components-in-an-undirected-graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)
- [word-search](https://leetcode.com/problems/word-search/)

# Linked lists
- [reverse-linked-list](https://leetcode.com/problems/reverse-linked-list/)
- [linked-list-cycle](https://leetcode.com/problems/linked-list-cycle/)
- [merge-two-sorted-lists](https://leetcode.com/problems/merge-two-sorted-lists/)
- [remove-nth-node-from-end-of-list](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)
- [reorder-list](https://leetcode.com/problems/reorder-list/)


# Two pointers
- [best-time-to-buy-and-sell-stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
- [3sum](https://leetcode.com/problems/3sum/)
- [container-with-most-water](https://leetcode.com/problems/container-with-most-water/)

# Binary Search
- [find-minimum-in-rotated-sorted-array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
- [search-in-rotated-sorted-array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
```
    def search(self, nums: List[int], target: int) -> int:
        left = 0
        right = len(nums)
        while left < right:
            mid = (left + right-1) // 2
            if nums[mid] == target: # check equals make it much easier to handle edge cases.
                return mid
            if nums[mid] < target:
                if nums[mid] < nums[left] and target >= nums[left]:
                    right = mid   # array is rotated that high end is in left, and target is greater than left.
                else:
                    left = mid+1
            else:
                if nums[mid] > nums[right-1] and target <= nums[right-1]:
                    left = mid+1  # array is rotated that low end is in right, and traget is smaller than right.
                else:
                    right = mid
        return -1
```
- [longest-increasing-subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)
# Bit manipulation
- [sum-of-two-integers](https://leetcode.com/problems/sum-of-two-integers/)

Python integers don't have fixed 32-bit, so have to use special techniques.  
mask = 0xFFFFFFFF can be used to only extract 32 bits to simulate C/C++ integers, then  
a & mask means its bit representation (two's complement), for instance, -1 -> 11111111111111111111111111111111  
however, ~ operator is different in python. **It is bitwise complement in python, but it is bitwise NOT in C/C++**.  
So in C/C++, to get absolute value of a nagative integer, it is ~a+1, which means flip all bits then +1.   
~a+1 is to also the way to get absolute value of a negative integer in Python. However, because -1 is not really 11111111111111111111111111111111 in python. 
the ~11111111111111111111111111111111+1 is actually  
    -11111111111111111111111111111111  
which is just its nagetive value. So ~a+1 is -a in python. Everything seems work. however, the trick is negative sign is not part of bit. So we have to use another trick to extract the nagative sign from two's complement bits. That is ~(a ^ mask), so  
-1 & mask -> 11111111111111111111111111111111  
~(11111111111111111111111111111111 ^ mask) -> -1  
or  
-((11111111111111111111111111111111 ^ mask) + 1)  

How come ~(a ^ mask) is the operator?   
To get the nagative number, we need to get absolute value, which is ~a+1 in C/C++. ~a can be achieved by a ^ mask. Then the absolute value is 
a ^ mask + 1, with negative sign, it is -(a^mask + 1), we also know ~a+1 is -a in python, so ~a = -a-1 = -(a+1). That also means  -(a^mask + 1) is ~(a^mask).

```
        mask = 0xFFFFFFFF        
        while b != 0:
            s = a ^ b
            t = (a ^ b) & mask
            b = ((a & b) << 1) & mask
            a = t                
        return a if a < 0x7FFFFFFF else ~(a ^ mask)
```
- [number-of-1-bits](https://leetcode.com/problems/number-of-1-bits/)
- [counting-bits](https://leetcode.com/problems/counting-bits/)
- [missing-number](https://leetcode.com/problems/missing-number/)
- [reverse-bits](https://leetcode.com/problems/reverse-bits/)

# Dynamnic programing
- [climbing-stairs](https://leetcode.com/problems/climbing-stairs/)
- [coin-change](https://leetcode.com/problems/coin-change/)
- [longest-common-subsequence](https://leetcode.com/problems/longest-common-subsequence/)
- [word-break](https://leetcode.com/problems/word-break/)
- [combination-sum-iv](https://leetcode.com/problems/combination-sum-iv/)
- [coin-change-2](https://leetcode.com/problems/coin-change-2/) very similar to above, but doesn't allow duplicates.
- [house-robber](https://leetcode.com/problems/house-robber/)
- [house-robber-ii](https://leetcode.com/problems/house-robber-ii/)
- [decode-ways](https://leetcode.com/problems/decode-ways/)
- [unique-paths](https://leetcode.com/problems/unique-paths/)

# Matrix
- [set-matrix-zeroes](https://leetcode.com/problems/set-matrix-zeroes/)
- [spiral-matrix](https://leetcode.com/problems/spiral-matrix/)
- [rotate-image](https://leetcode.com/problems/rotate-image/)

# Sliding window
- [longest-substring-without-repeating-characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
- [longest-repeating-character-replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
- [minimum-window-substring](https://leetcode.com/problems/minimum-window-substring/)

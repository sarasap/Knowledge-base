
Patterns 

1. Fixed Window - The window size never changes.
Clues
- "Size K"
- "Length K"
- "Every K consecutive elements"
``` python
window_sum += nums[right]
if window size > k:   
	window_sum -= nums[left]    
	left += 1
```
### Common Problems

- Maximum average subarray
- Find all anagrams
- Average of every window size K

2. Pattern 2: Variable-Size Window (Expand and Shrink)
Clues
- Longest substring
- Smallest subarray
- At most K
- No duplicates
- Distinct characters
```python
left = 0
for right in range(n):
    add nums[right]
    while window_invalid:
        remove nums[left]
        left += 1
    update answer
```

Example
Longest substring without repeating characters.

3. Pattern 3: Longest Window Satisfying Condition
Clues
- Longest
- Maximum length
- At most K something

``` python
for right:
    add element
    while invalid:
        shrink
    ans = max(ans, right - left + 1)
```

Example
Longest substring with at most 2 distinct characters.

4. Smallest Window Satisfying Condition-opposite of Pattern 3.
5. At Most K
	 Count subarrays with at most K distinct numbers.
	 
	 Maintain:
``` python
freq mapdistinct_count
```

Shrink while:
``` python
distinct_count > k
```

6. Exactly K- solve  - solve atmost k and atmost k-1 
```python
exactly_k = atMost(k) - atMost(k-1)
```
```python
from collections import Counter

def atMostK(nums, k):
    freq = Counter()
    left = 0
    ans = 0
    for right in range(len(nums)):
        freq[nums[right]] += 1
        while len(freq) > k:
            freq[nums[left]] -= 1
            if freq[nums[left]] == 0:
                del freq[nums[left]]
            left += 1
        ans += right - left + 1
    return ans
```

7. Sliding Window + Frequency Map

Clues
- Distinct characters
- Anagrams
- Character replacement
- Permutations

8. Pattern 8: Sliding Window + Monotonic Queue
Clues
- Maximum/minimum in every window
- Window size K
```python
while deque and nums[deque[-1]] < nums[right]:
    deque.pop()
```



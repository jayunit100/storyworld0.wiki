# The problem

Given an integer array nums, find 3 numbers sorted by both VALUE as well as INDEX.

```
for nums:
   find i j k s.t. 
   1) i < j < k # sorted by index
   2) nums[i] < nums[j] < nums[k] # sorted by value
```

## On Paper

The solution wound up being simple.

- Find the minimum
- Find the second minimum
- Find any number < than the second minimum
With one caveat:
- Continue assuming the first minimum you saw is the global minimum. but update it anytime you see something lower.
- Also, make sure to update the second minimum.
- Dont ever worry if you reach a point where the first minimum becomes greater than the second minimum, the fact that AT SOME POINT it was less than the second minimum means there is 

```
i....j....k
```

So you might get

```
i j     k
0,1,0,1,2
```
or 
```
i j i k
7 8 1 9
```
In the second situation, your NEWEST i is < AFTER your newest J. but that doesnt matter
b/c AT SOME POINT i was < j (7<8).
This makes the algorithm resilient
```
i j i j k
7 8 1 2 3
```
That is, since "i" got updated to 1, it means that EVEN IF 9 wasnt on the tail, we could still find the tail end 1 2 3 sequence.


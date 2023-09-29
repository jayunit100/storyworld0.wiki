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

## Ultimate Solution

The solution lies in taking two simple unit tests, and making them pass

```
omment = '''
[4,5,6] Pass
[0,2,0,3] Pass
[7,8,7] Fail
'''
import sys
class Solution:
    def increasingTriplet(self, nums: List[int]) -> bool:
        maxx = sys.maxsize
        iValue = sys.maxsize # we want i to be THE SMALLEST so start it high, so it passes if > tests.
        jValue = sys.maxsize * 1 # We want J to get smaller so we start it higher so it passes if > tests.
        kValue = sys.maxsize * -1 # This K needs to be maxed out ! So start it low so it passes if < tests!
        
        # [ 0 , 2 , 0 , 3 ]
        for k,v in enumerate(nums):
            # 0: 0 < iValue=sys.maxsize, so now iValue=0
            # 2: 2 < 0 NOT TRUE
            # 0: 0 < 0 NOT TRUE nothing to do
            # 3: 3 < 0 NOT TRUE
            if v < iValue:                    
                iValue = v
            # 0: now iValue is == v since above condition, so nothing to do here
            # 2: 2 > 0 TRUE, so proceed in...
            # 0: 0 !> 0
            # 3: 3 > 0... maybe a new J Value....
            if v > iValue:
                # 2: jValue (MAX) is WAY bigger thatn 2.  So definetly knock it down to 2.
                # 3: 2 > 3 NOT TRUE. No need to bump j down. its already lower than 3.
                if jValue > v:
                    jValue = v
            # 0: jValue is massive, nothing is beeting it yet
            # 2: !> 2... skip
            # 0: 0 NOT > 2... not a possible k candidate
            # 3: 3 > 2 ### Yes ! Possible k?
            if v > jValue:
                # 3: 3 > negative infinity. So... yes!
                if v > kValue:
                    kValue=v
                    # micdrop
                    return True
        return False
```
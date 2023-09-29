# The problem

Given an integer array nums, find 3 numbers sorted by both VALUE as well as INDEX.

```
for nums:
   find i j k s.t. 
   1) i < j < k # sorted by index
   2) nums[i] < nums[j] < nums[k] # sorted by value
```


## On Paper

Lets try a big example:

```
1 0 0 0 0 0 0 0 0 0 0 0 0 3 0 0 0 0 0 0 0 0 10000 0 0 0 0 1 1 1 1 1 1 1 0 0 0 0 0 0 0 999999
```

By eye, how would you solve this?  Something like:
- scan 1, is 0 greater? No.  Ok, `[0,1]` isnt a solution.
- hmmmm... can I find a big number? Yeah, 999999 !
- Ok.  Lets use that in the solution.  Can I find a number < 9999 ? 
- .... 0? Ok.  I'll hold on to that....
  - whoops. NEver found a -1.
- ..... anything > 0 ? .... 
- YES ! 1.
- Ok, i found 3 numbers 9999, 1, 0.  Now lemme make sure:
  - 0 happens sometime before 1
  - 999999 happens AFTER 1
- Jot down their indices.  
- Solved !

## The problem w/ this solution.

This solution is realllly costly.  It required alot of jumping around and trial and error based on intuition of numbers.  However theres some nice things about it.
- as soon as we found the max, in linear time, we have at least ONE constraint.
- as soon as we found the min, in linear time, we have ANOTHER constraint.
At that point, in linear time, we can just try to find SOMETHING between those two.  Really anything will do. However that might break down if the max is ill placed...

```
[ 99999 0 0 0 1 2 ]
``` 

In this case *2* is our superstar.  Without it, theres simply no way we can come up w/ i<j<k AND a[i]<a[j]<a[k].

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
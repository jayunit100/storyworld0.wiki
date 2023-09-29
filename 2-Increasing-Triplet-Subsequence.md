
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
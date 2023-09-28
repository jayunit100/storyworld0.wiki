## Be ready to solve it multiple ways

It's clear this problem has a dumb solution:
```
for each number n at index i:
   x = 1
   for n2 = each number other than n :
       x = x * n2
   n[i] = x
```

But the goal of the solution is to find an optimial one.  The first thing to do is go from n^2 to n.
The way you do that? 

```
1 2 3 4 --> 1  1 2 6  ### calculate the total product of all numbers to the LEFT of i, store it in i
        --> 24 12 4 1 ### calculate the total product of all numbers to the RIGHT of i, store that in i
        ______________
            24 12 8 6
```

Now the next section (we'll add later) is... how to trim the amount to extra arrays from 3 (left, right, output) to 2 (just output). Note that there is no requirement to do this "in place".  


## Ultimate solution.

The ultimate solution lies in initially doing the nested array, then implementing 
the algorithm where you do a double passthrough to make left/right arrays, and then finally
condensing the right array passthrough into a "as-you-go" multiplication, with the fundamental equation being:

```
   # Running multiplier from the RIGHT side, keeps getting larger...
   x *= nums[i+1]
   # Output = the LEFT components times the current RIGHT side multiplier.... 
   output[i] = output[i]*x

   # i.e. @ i = 2, you get
   # x *= 4            ### nums[3] is the final array element, 4
   # output[2] = 4 * 2 ### 2 is the value of output[2], which is the 3rd array element  
```
Visually, thinking of `output[2]`, you get .... 
```
   #           * <------- output[2] is this column
   # [   1  1  2  6  ]
   # [   24 12 8  6  ]
```
Overall the code is:
```
def productExceptSelf(self, nums: List[int]) -> List[int]:
        output = [1]*len(nums)
        x = 1
        # starting from here ---> (0,1) (1,2) (2,3) (3,4)
        for i,v in enumerate(nums):
            if i == 0:
                continue
            # i = 1,2 or 3
            x *= nums[i-1]
            # input = _ 2 3 4
            # output = _ 1 2 6
            output[i] = x

        # a = (0,1) (1,2) (2,3) (3,4) <------ starting from here...        
        # out = (0,1) (1,1) (2,2) (3,6) 
        # final_out = (0,24) (1,12) (2,8) (3,6)
        x = 1
        # [3,-1) by -1
        for i in range(len(nums)-1,-1,-1):
            if i == len(nums)-1:
                continue
            # i = 2, x= 1 * 4 * 2 --> x = 8
            x *= nums[i+1]
            output[i] = output[i]*x
        return output
```

However its a worthy excersize to ask yourself - can you prove why you cannot do this in place? 



## The Unit Test
Assuming you now know how to program from the previous examples.  The first thing you should do is make a unit test:
```
class TestArrayExceptSelf(unittest.TestCase):
    def test_1(self):
        self.assertEqual(array_except_self([1,2,3,4]), [24,12,8,6])
    def test_2(self):
        self.assertEqual(array_except_self2([1,2,3,4]), array_except_self([1,2,3,4]))
    def test_3(self):
        self.assertEqual(array_except_self
```

# The code
```
import unittest
import math
import random

comment = '''
Exploring the 'array except self' problem.

    [1,2,3,4] --> [24,12,8,6]

    ### Implementation 1
    left [1,   1,  2, 6  ]
    right[24, 12,  4, 1 ]
    output_array = 
    
    ### Implementation 2
    [1, 2, 3, 4]
    [24, 12, 4, 1]

    ### Implementation 3
    Same, but eliminate the right array.

    output_array = [  ]
'''

import functools

def mult(x,y):
    return x*y

def left_of(array, i):
    if i <= 0:
        return 1
    return array[i-1]
def right_of(array, i):
    if i >= len(array)-1:
        return 1
    return array[i+1]

def array_except_self3(array):
    left = [1]*len(array)

    ### Use "left" as the output array...
    curr_left = 1
    for i in range(0, len(array), 1):
        left [i] = left_of(array,i)*curr_left
        curr_left = left[i]

    ## 1 2 3 4
    ## 1 1 2 6 <-- left

    ## 24 12 8 6
    right_neigbors = 1
    # 3, 2, 1, 0
    for i in range(len(array)-1,-1,-1):
        # left[3] = 
        #   1 <--- running 
        #   * 6 <-- left[3]
        left[i] = right_neigbors * left[i]
        right_neigbors *= array[i]

    return left


def array_except_self2(array):
    new_array = [1]*len(array)
    left = [1]*len(array)
    right = [1]*len(array)
    curr_left = 1
    # 0, 1, 2, 3
    ### I forgot that array indices were [0, 3)
    for i in range(0, len(array), 1):
        left [i] = left_of(array,i)*curr_left
        curr_left = left[i]

    curr_right = 1
    # [3, 0)
    # 3,2,1,0
    for i in range(len(array)-1,-1,-1):
        right [i] = right_of(array,i)*curr_right
        curr_right = right[i]

    for i in range(0, len(array), 1):
        new_array[i] = left[i] * right[i]

    print("\n LEFT = ",left)
    print("\n RIGHT = ", right)
    print("==>",new_array)
    return new_array

def array_except_self(array):
    new_array = []
    for i in range(0,len(array),1):
        mult = 1
        for ii,vv in enumerate(array):
            if ii!=i:
                mult=mult*vv
        new_array.append(mult)
    print(new_array)
    return new_array3([1,2,3,4]), array_except_self([1,2,3,4]))

if __name__ == "__main__":
    unittest.main()
    #array_except_self([9,8,7,5,0])
```
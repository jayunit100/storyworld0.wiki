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

## So the solution involves guessing smartly
????
## The problem

This problem can be solved from the intuition you derive by, very methodically, solving it at large scale.
Given an array, calculate the product of all numbers in the array other than the current index, and output the new array.

So for example:
```
[1, 2, 3, 4] ---> [24, ....]
```

Because, 2*3*4 replaces the zero'th index.  Exapnding that:

```
[1, 2, 3, 4] ---> [24, 12, ...]
```

Because excluding `2`, the FIRST index is now 1*3*4 = 12.

And so on.


## Take out a pencil

First, take out a pencil, first and try to solve it for this array:

```
[ 13 7 5 2 ] 
```

As you solve it you'll notice the factors of two percolating throughout: 

```
[ 13 7 5 2 ] 
[70, 130, 182, 455]
```

In the above array, we can see




## Solving it
It's clear this problem has a dumb solution:

```
for each number n at index i:
   x = 1
   for n2 = each number other than n :
       x = x * n2
   n[i] = x
```

But the goal of the solution is to find an optimial one. The first thing to do is go from n^2 to n. The way you do that?

```
1 2 3 4 --> 1  1 2 6  ### calculate the total product of all numbers to the LEFT of i, store it in i
        --> 24 12 4 1 ### calculate the total product of all numbers to the RIGHT of i, store that in i
        ______________
            24 12 8 6
```

Now the next section (we'll add later) is... how to trim the amount to extra arrays from 3 (left, right, output) to 2 (just output). Note that there is no requirement to do this "in place".


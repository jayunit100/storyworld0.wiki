
### Two Sum: Python

In python this looks like this:

```
    # i is the "index" of the value.  For example, the index of "1" is 0.
    for i,v in range [1,2,3,4]:
        # ii is the "index" of the OTHER value.  For example, the index of "1" is 0.
        for ii,vv in range [1,2,3,4]:
            if v + vv == 5:
            # return the values that added to 5
            return v, vv
```

### Two Sum: Generalizing the solution

If we 
- replace the `[1,2,3,4]` with a **variable** then that variable can be an input to our program.  It's the "original list" of numbers
we want to test.
- replace the `5` with a **variable** then that variable, ALSO, can be an input to our program.  It's the "target" we want to reach when we sum our numbers.

Then our program looks like this, and it generalizes the solution to the two-sum problem.

```

    # NOTE: We assume you only want to see if TWO numbers are adding up to something.
    # i is the "index" of the value.  For example, the index of "1" is 0.
    for i,v in range candidates:
        # ii is the "index" of the OTHER value.  For example, the index of "1" is 0.
        for ii,vv in range candidates:
            # Add this i vs ii check, so that we never allow reusing the same number twice...
            if i != ii:
                if v + vv == 5:
                # return the values that added to 5
                return v, vv

```

## Two Sum: Running time

Any time you see a loop, in another loop, it's "N^2".  In otherwords, you iterate the multiple times, for every
element the list has.  i.e.

```
    # this algorithim is an n^3 algorithm.  Because we would print i n*n*n times.  
    for i in n:
        for i in n:
            for i in n:
                print(i) 
```

The lesson to be learned here is that nesting loops in a computer program is expensive and results in quadratic increase in the amount of operations a program does.  Once you learn how to use a hashtable or map, you can begin to "look things up" instead of blindly iterating through an entire list.  

Once you have a lookup table, though, you simply are trading time for space: Spending more memory to save an intermediate representation of the data, then if you had just calculated it all on the fly.

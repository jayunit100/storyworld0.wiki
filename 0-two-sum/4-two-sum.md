## Two Sum: The mathematics of N choose K

The general problem of the two sum problem poses a question: 

    How many times, can I select "two things" out of a collection of "N things"?

Each such event gives us one possible answer to the original problem of "is there a combination of two things which sum up to a value".


However, to GENERALIZE our solution we cant just make more and more for loops.  We need to continually loop, over and over again, depending on how many different things we want to choose.  

For example... lets take `numbers = [1,2,3,4,5,6,7,25,25,25,25]`.  In this case, we know that the last 4 numbers will
satisfy (100,4).

```
      numbers = [1,2,3,4,5,6,7,25,25,25,25]
      for i, v in enumerate(numbers):
        for ii, vv in enumerate( numbers) :
            for iii, vvv in enumerate  (numbers):
                for iiii, vvvv in enumerate(numbers):
                    ### Trick to check if the number of unique elements in our final test set is == 4.
                    ### because, remember, we arent allowed to reuse the same # twice.
                    if len({i:1,ii:1,iii:1,iiii:1}) == 4:
                        # ignore the above line if your new to programming.  you'll get it eventually :)
                        if v + vv + vvv + vvvv == 100:
                            print(i,ii,iii,iii, "=>", v,vv,vvv,vvvv , "=", 100)
```

The point of this horrendous function above is to demonstrate that, for every possible number
of items we might be interested in, our current solution has to be completely re-written.

## N Sum: Can we generalize the Two sum solution?

- One way to generalize our solution would be to autogenerate code somehow, and then run it. Yuck.
- But maybe theres a recursive solution?

Actually you can, because  imagine that we want to calculate "kSum" where:

- n =  a list of numbers (like say, `[3,1,10]`).
- k =  a number (i.e. two, for two-sum), in this next example, we'll use `2` again.
- t = a **target** number (like 4).
Then you could imagine a function:
```
ksum([3,1,10], 2, 4)
```
This function would:
- pick 3, and then run `ksum([1,10],1)` because
  - if you PICK 3, then theres only 2 numbers left, 1 and 10
  - since the target is 4, 4-3=1, and so the NEW target you want to sum up to is 1.
Then intuitively:
- `ksum([1,10],1, 1)` is obviously solvable in a trival way - theres exactly ONE way to pick ONE number from `[1,10]` such that 3+n=4.  

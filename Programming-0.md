# Math and programming puzzles

See https://gist.githubusercontent.com/krishnadey30/88c4e2f601e96597974c00185e479532/raw/792b08b799358fb3b93eb12397ed7dc2aadf0b15/LeetCodeQuestions.md for a plaintext link to the problem titles.

Some of these puzzles assume you have a mentor that knows basic programming and mathematics. A quick introduction to 
python, the simplest programming language to learn, is here.  It is perfect for learning about computer science puzzles without
being an expert engineer.

[[python-pet-store]]

## Two Sum

This is one of the simplest programming problems that you'll ever work on.  But it's magical in the way it explores "n-choose-k" as well as how it evolves from a simple problem to a complex, generalizable problem.

### Two sum: Manually 

Imagine you have a `list` of numbers.  `[1,2,3,4]`.  Can you tell me if any "2" of these add up to 5? 

```

3+1 no
1+2 no
1+4 yes <-- Yes !
```

How did you do that? well, I guess you planned on randomly trying combinations of 2.  But, what if you did something ordered:
```
1+1
1+3
1+4
...
2+3
2+4
...
3+4
```

### Two Sum: Algorithm

In this case you would have defined an "algorithm", which had a deterministic way of working:

```
For every number in the list:
   Look at every other number in the list:
        if they add to X, return them
```

this would be your first computer program.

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

## Two Sum: The mathematics of N choose K

The general problem of the two sum problem poses a question: How many times, can I select "two things" out of a collection of "N things"?  Each such event gives us one possible answer to the original problem of "is there a combination of two things which sum up to a value".


However, to GENERALIZE our solution we cant just make more and more for loops.  We need to continually loop, over and over again, depending on how many different things we want to choose.  For example:


# Math and programming puzzles

See https://gist.githubusercontent.com/krishnadey30/88c4e2f601e96597974c00185e479532/raw/792b08b799358fb3b93eb12397ed7dc2aadf0b15/LeetCodeQuestions.md for a plaintext link to the problem titles.

Some of these puzzles assume you have a mentor that knows basic programming and mathematics. A quick introduction to 
python, the simplest programming language to learn, is here.  It is perfect for learning about computer science puzzles without
being an expert engineer.

[[python-pet-store]]

## Two Sum

This is one of the simplest programming problems that you'll ever work on.  But it's magical in the way it explores "n-choose-k" as well as how it evolves from a simple problem to a complex, generalizable problem.

### Two sum: Manually 

Imagine you have a `list` of numbers.  `[1,2,3,4]`.  Can you tell me if any "2" of these add up to 5? 

```

3+1 no
1+2 no
1+4 yes <-- Yes !
```

How did you do that? well, I guess you planned on randomly trying combinations of 2.  But, what if you did something ordered:
```
1+1
1+3
1+4
...
2+3
2+4
...
3+4
```

### Two Sum: Algorithm

In this case you would have defined an "algorithm", which had a deterministic way of working:

```
For every number in the list:
   Look at every other number in the list:
        if they add to X, return them
```

this would be your first computer program.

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

## Two Sum: The mathematics of N choose K

The general problem of the two sum problem poses a question: How many times, can I select "two things" out of a collection of "N things"?  Each such event gives us one possible answer to the original problem of "is there a combination of two things which sum up to a value".


However, to GENERALIZE our solution we cant just make more and more for loops.  We need to continually loop, over and over again, depending on how many different things we want to choose.  

For example... lets take `numbers = [1,2,3,4,5,6,7,25,25,25,25]`.  In this case, we know that the last 4 numbers will
satisfy (100,4).

```
2 numbers = [1,2,3,4,5,6,7,25,25,25,25]
3 for i, v in enumerate(numbers):
4    for ii, vv in enumerate( numbers) :
5        for iii, vvv in enumerate  (numbers):
6            for iiii, vvvv in enumerate(numbers):
7                ### Trick to check if the number of unique elements in our final test set is == 4.
8                ### because, remember, we arent allowed to reuse the same # twice.
9                if len({i:1,ii:1,iii:1,iiii:1}) == 4:
10                    # ignore the above line if your new to programming.  you'll get it eventually :)
11                    if v + vv + vvv + vvvv == 100:
12                        print(i,ii,iii,iii, "=>", v,vv,vvv,vvvv , "=", 100)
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

So we have
```
ksum([3,1,10], 2, 4)...

try? 3  + ( ksum([3,1,10]-{3}, 1, 1) = ksum([3,1,0]-{3}, 1, 1) = 1 ) = 3 + 1 = 4
try? 1 ... 
try? 10 ...
```

We thus have a suggestion for a program:
```
for every n0 in the list of numbers:
   calculate wether there is any ksum for up to n-1 choices of numbers, that adds to t-n0.
```

This way, we can provide an arbitrary list of numbers, and an arbitrary "k" value (of how many numbers we can choose), and recursively calculate the solution by assuming that eventually, at the bottom once k = 1, theres a trivial way to solve `kSum(n, 1, t)`, by just iterating through all of "n" and seeing if n0=t.

Lets now write the code for this

```
......
```



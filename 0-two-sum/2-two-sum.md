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
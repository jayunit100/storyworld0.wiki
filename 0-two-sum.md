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

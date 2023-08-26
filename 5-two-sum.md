# Math and programming puzzles

See https://gist.githubusercontent.com/krishnadey30/88c4e2f601e96597974c00185e479532/raw/792b08b799358fb3b93eb12397ed7dc2aadf0b15/LeetCodeQuestions.md for a plaintext link to the problem titles.

Some of these puzzles assume you have a mentor that knows basic programming and mathematics. A quick introduction to 
python, the simplest programming language to learn, is here.  It is perfect for learning about computer science puzzles without
being an expert engineer.

[[python-pet-store]]

## Ksum (playing with the psuedocode)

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



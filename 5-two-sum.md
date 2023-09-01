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

    try? 
         3  + ( 
                 ksum([3,1,10]-{3}, 1, 1) = 4 
         )
    try? 1 ... 
    try? 10 ...
```

We landed our solution on the first shot: 
- Picking 3, with the goal of *summing to 4*
- We could then search the list `[1,10]` for something that solved 3 + x = 4
- This translates to `n choose 1` such, such that the sum of the choices = 1... 
- The answer to that is , of course, 1, which was the first element in `[1,10]`

Thus, we can solve the "pick 2" out of `[3,1,10]` which sum to 4, by
- describing it as `ksum([3,1,10], 2, 4)` and then observing the recursive solution of `n choose 2` which breaks down into
  - pick the first number, out of the total `k`, and remove it from the list (thats where we picked 3)
  - then see if you can generate whats remaining, by adding up to `k-1` elements to the original choices (thats where we picked 1) 


This naturally suggests a program we can write, i.e. in python.  Thats what we'll do next.  But make sure you trace this algorithm out by hand first.
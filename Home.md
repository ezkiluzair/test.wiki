# Introduction

The two files named hello-world.py and guess-simple.py are, as mentioned in README.md, directly taken from somewhere else, hence requiring no explanation. The file guess-genre.py is the one that is supposed to be the answer to the Python coding challenge. It is modified from colour-guessing game into a music-genre-guessing game. The instruction given (as far as I can recall) are as follows:
1. Modify the original code to change the programme from colour-guessing to music-genre-guessing.
2. Interns may provide extra features to the programme such as giving the user clue if they guessed wrong.
These conditions have managed to be fulfilled by the uploaded code. The code has been tested extensively and the writer confirms that it is _runnable_.

# How it Runs

The programme starts by showing
``` 
Guess the music genre!
What genre of music am I thinking of?
```
and asks the user to type in any genre that they think the programme is thinking of. Let's say the answer is Classical. If the user answers correctly, the programme will show the following.
```
Congratulations you got it right! The genre is Classical.
```

But, if the user types in rock for example (which is incorrect), the programme will show the following.
```
Sorry, rock is wrong. Please try again.
What genre of music am I thinking of?
```

When the user guesses wrong for the third time, a clue will be given as shown below.
```
You have guessed three times and the answer is not <user's answer>. Here's a clue: Orchestra. Try again.
What genre of music am I thinking of?
```

If somehow the user continues to guess incorrectly, the program will show
```
Can't believe you still guessed wrong.
What genre of music am I thinking of?
```
indefinitely, until the user manages to give the correct answer.

# Diving into The Code

Within the code itself, comments are occasionally inserted in certain areas to briefly explain what the writer is trying to achieve.

## Elements

The code contains all the following elements as required.
* Random function
* Variables
* Integers
* Input/Output
* Print
* While loops
* If/Else statements

## Dividing into a few Sections

Abc def ghijk lmnop.

***
Qrstuv wxy and z.

***

Alif ba ta that gym ha kho.
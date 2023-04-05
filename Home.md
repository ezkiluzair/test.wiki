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

## Dividing Into a Few Sections

The program starts with a comment `!/usr/...` whose explanation goes beyond the scope of this project. It has something to do with execution via command but is only viable in operating systems such as MacOS and Linux but not Windows.

***

The line `import random` is to **import** a module called **random** within which has some useful functions that will be used later.

***

In line 5, a function is defined and named `main`. The function is described by line 6 and the first thing it does is from line 7: `print("Guess the music genre!")`.

***

Music genres are listed in line 10 and assigned into a variable named `genres`. Below it, clues corresponding to each genre are listed **in the same order** and assigned into the variable `clues`.

***

To let the computer choose only **one** genre, and thus automatically know which clue corresponds to that specific genre, variable `s` is added, where `s` is the length of the list `genres` minus 1. In this case, the list `genres` contains 7 items, so `s` is equal to 6. Next, another variable `x` is added which has an integer value randomly chosen by the computer (using `random.randint`) within the range of 0 to `s` (which is 6). From this integer, **one** specific genre can be chosen and thus its clue. If `x` is 0, `genres[x]` pulls out the first item in `genres`, if `x` is 1, the second item, and so on and so forth. Another function `lower()` on line 16 simply converts the string (of one specific item from the list) to lowercase. This is useful to allow the user's input to be not case-sensitive. So here, the variable `genre` is one specific genre and `clue` is, should be clear by now, its clue.

***

Two more variables are added.
* `user_guess`: Its name is self-explanatory. It is set to be a string (`= "nothing"`), which by right could be any string but *has* to be a string in order for the function `lower()` to work later in line 22.
* `token`: It is an integer and the idea is to find a method that can give the user a few chances of answering without being given any clue.

***

Line 22 is where the While loop starts. The statement `while user_guess.lower() != genre:` states that as long as the variable `user_guess` (in all lowercase, because `lower()`) is NOT equal to `genre`, anything that comes after will be executed. Since `user_guess` has an initial value of `"nothing"`, the following lines are executed:
* line 23: `input()` receives an input from the user, `str(input())` converts that input into a string, and finally the value is assigned to the variable `user_guess`.
* line 24: Every time the user takes a guess, the variable `token` will be reduced by 1.
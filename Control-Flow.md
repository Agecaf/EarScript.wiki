# Control Flow

In EarScript, there's many ways to controls the flow of a program, some of which have direct analogues in other programming languages,
others which fit naturally into EarScript whose analogues are much more verbose.

The quintessential example is the loop `n` times loop, whose analogue in other programming languages might be a for loop.


```
# In EarScript
[10
    # Loop content
]
```
```javascript
// In JavaScript
for (let i = 0; i < 10; i++ ) {
    // Loop content
}
```

We can use this loop to print the first ten natural numbers, starting with 0;
```
[10 . +]  # Output: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

Another useful loop is the infinite loop `[i`, which just loops forever.
It can be escaped as we'll see soon. Note that usually machines are
run by a fixed number of steps at a time to avoid programs that never end causing problems.

```
\ncol2 =0>=1>   # Initialize table to [0 1]
[i .>]          # Output: 0, 1, 0, 1, 0, 1, ...
```

The `[` loop, with an empty tail (or a tail equal to 1),
behaves partially like brainfuck's `[]` loops; they continue to loop until the
value of the current cell is 0.
```
# Countdown
,        # Get user input
(le0~)   # Terminate program if less than or equal to 0
[.-]     # Loop until 0; output, then decrease by 1.
.        # Final output
```

The other behavior of brainfuck's `[]` operators is that
the content inside the brackets is skipped if the current value is zero.
This is instead replicated by the `()` conditional delimiters
So if you want to translate brainfuck code to EarScript, you
just need to replace `[` with `([` and `]` with `])`.
Let's translate a Hello World program from brainfuck to EarScript.

```brainfuck
+++++++++++[>++++++>+++++++++>++++++++>++++>+++>+<<<<<<-]>+++
+++.>++.+++++++..+++.>>.>-.<<-.<.+++.------.--------.>>>+.>-.
```
```
\ncol10 # This program needs a few more columns than 1.
+++++++++++([>++++++>+++++++++>++++++++>++++>+++>+<<<<<<-])>+++
+++.>++.+++++++..+++.>>.>-.<<-.<.+++.------.--------.>>>+.>-.
```
```
\ncol10
+11([> +6 > +9 > +8 > +4 > +3 > +1 <6-])
> +6. > +2.+7..+3. > 2. > -. < 2-. < .+3.-6.-8. > 3+. > -.
```
This particular example doesn't need the `()` though.

Let's look at more conditionals that are available in EarScript.
```
,      # Get user input
(eq0   # If it is 0
=42.   #   Output 42.
|      # Else
=0.    #   Output 0
)      # End if
=1.    # Output 1
```
The head `(eq` checks if the current value is equal to the value of the tail,
and if so does the first branch, otherwise does the second branch if it exists,
and finally continues with the execution.
The previous example would output `42, 1,` if the user input is `0`,
and would output `0, 1,` otherwise. 

There's more conditional delimiters for 
- `(lt` less than
- `(gt` greater than
- `(le` less than or equal
- `(ge` greater than or equal

```
# Ping pong values between 0 and n
$main $n,$x=$   # Get user input, set x to 1
$n(le1~)$       # Ends program if n is negative
[i              # Infinite loop
.               # Output
+x              # Increase by x
(ge_n $x=_1$)   # if greater than or equal to n, set x to -1
(le0 $x=$)      # if less than or equal to 0, set x to 1
]               # Loop forever
```

As you can see, loops like `[10`, `[` and `[i` have a single **branch**,
whereas conditionals can have one or two branches;
this is analogous to other programming languages
where you can have an `if () { ... }` statement with one branch,
or an `if () { ... } else { ... }` statement with two branches.
In EarScript, branches are separated by the separator delimiter `|`.

The switch delimiters, whose operator character is `{`, 
have two or more branches, and they can be quite useful.

The sequencer `{` will first go through the first branch,
then the next time it is run it will go through the second one, 
and so on.
```
[12 {=1|=2|=3} . ] # Output: 1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3
```

The randomizer `{r`, on the other hand, 
will choose randomly every time it arrives there.
```
[12 {r=1|=2|=3} . ] # Output Example: 1, 1, 1, 3, 2, 1, 2, 2, 2, 3, 1, 3,  
```

By combining loops, conditionals and switch delimiters,
it is possible to have very complex control flow in EarScript!


## Flow Operators

There are a few more ways to control flow more directly, through flow operators,
which behave like `goto` statements in other languages.

```
# Numbers 1 to 10.
'start       # Jump to label start
@func        # Label func
+.           # Add and output
~            # Return to previous location
@start       # Label start
[10          # Loop 10 times
"func        # Go to label func, then return back here
]            # End loop
```

You can set labels with the `@` operator,
and you can directly go to them with the `'` operator.
This will forget where you used to be, and is good for
having code flow from one place to another.

Alternatively, you can use `"` to go to a label but
add to a call stack the location you left from,
and `~` will return you there. 
This can be used to make function-like behavior.

If the call stack is empty, `~` ends the program.

----
[Prev: Table Movement & Manipulation](https://github.com/Agecaf/EarScript/wiki/Table-Movement-and-Manipulation) \
[Back to Wiki Home](https://github.com/Agecaf/EarScript/wiki#getting-started-beginners-guide)
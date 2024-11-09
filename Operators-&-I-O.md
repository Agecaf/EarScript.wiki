# Operators & I/O

You can [try EarScript online!](https://agecaf.github.io/EarScript/tryonline/)

You can directly change the value inside a cell by using the assignment operator `=`,
and you can use the default output with `.`, which is also equivalent to `.1`.

```
=42 .    # Output: 42
=_1 .    # Output: -1
```

You can use `+`, `-` and `*` for addition, subtraction and multiplication.

```
=2 +3 .    # Output: 5
=2 -3 .    # Output: -1
=2 *3 .    # Output: 6
```

Division with `/` is slightly more complex because we're using integer division,
which works nicely when we're dividing by a divisor, 
but otherwise `=a /b` gives us the the largest number such that, multiplied by `b` is less than or equal to `a`.

```
=13  /5 .   # Output: 2
=_13 /5 .   # Output: -3
```

We also have a modulo `%` operator, which for `=a %b` will give a number between `0` and `b` (including `0` and excluding `b`),
which is congruent to `a` modulo `|b|`.
```
 =13  %5 .  # Output: 3
=_13  %5 .  # Output: 2
 =13 %_5 .  # Output: -2
=_13 %_5 .  # Output: -3
```

> Do not divide or take modulo by zero.

We can use standard input by using `,`. Let's try making a program that doubles our input!
```
# Doubles user input
, *2 .
```

-------
[Next: Table Movement & Manipulation](https://github.com/Agecaf/EarScript/wiki/Table-Movement-and-Manipulation) \
[Prev: EarScript Code & Tokens](https://github.com/Agecaf/EarScript/wiki/EarScript-Code-&-Tokens) \
[Back to Wiki Home](https://github.com/Agecaf/EarScript/wiki#getting-started-beginners-guide)
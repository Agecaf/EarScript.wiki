# EarScript Machines

EarScript code defines the behaviour of an **EarScript virtual machine**, which we call a **machine** for short. EarScript machines are only really good at working with integers, which are mainly stored in **tables**.

A **table** is a 2D array of integers, each contained on one of the table's **cells**. Each table has a **pen** which points at one of the table's cells, this cell is called the **current cell**.

> Here's an example of a table with 2 rows and 3 columns, whose pen points at the number 4.
> ||||
> |:---:|:---:|:---:|
> |0|1|2|
> |3|[ 4 ]|5|

The machine can follow many different types of instructions such as;
- change the values of the integers inside the current table's current cell. 
- change the current table, and create new tables. 
- resize a table. 
- move a table's pen.

> A machine starts with one table, and each new table starts by default as a 1x1 table with a zero in its only cell.
> ||
> |---|
> |[ 0 ]|

Other than the tables it manages,  the machine also keeps track of the **code** it is running. Which in some cases may have internal state of its own. For example the `[10 ]` loop will run a branch of code 10 times, and the code's state itself keeps track of how many times it has looped already.


## Customising machines

Each machine might be slightly different! 

You can change the way the machine's input and output connect to the rest of an application or to other machines. 

For example, in [Try EarScript online!](https://agecaf.github.io/EarScript/tryonline/),
the default output `.` prints the current cell's value followed by a comma, 
the `.2` output prints the current table, and the `.3` output prints a newline; whereas the default input `,` prompts the user to input a number.

----
[Next: EarScript Code & Tokens](https://github.com/Agecaf/EarScript/wiki/EarScript-Code-&-Tokens)\
[Back to Wiki Home](https://github.com/Agecaf/EarScript/wiki#getting-started-beginners-guide)
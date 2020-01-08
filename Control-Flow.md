## Note this page is still in development bug @NonstickAtom785 or @Zeda to get this finished.

# Control Flow

If you already know how to use BASIC control flow you can skip to the next
section on Grammer's control flow perks. `If` not, then read up on this section
before moving on. There is a lot of info to retain.

Control Flow is the ability to control the flow of your program. We do this by
using commands such as `If`, `While`, `Repeat`, `For`, and `Goto`/`Lbl`.

## Code Blocks and Loops

## Using If-Then-Else

If I use `If` in a program `Then`, *if* the statement is true *then* the
following code will be executed until the corresponding `End` token is reached.

Code:
```
If 1
Then
<<<code to execute>>>
End
```
*Note: In Grammer, `true` simply means non-zero, while `0` is `false`, as in
TI-BASIC.*

However, as in TI-BASIC, if we only need to execute one line of code, `Then` and
`End` can be omitted.

Code:
```
If 1
<<<code to execute>>>
```

If I use an `If`, `Then`, and `Else` in a single block _then_ if the statement
is true, the following code will be executed until the `Else` token. If the
statement is false the code under `Else` will be executed until the
corresponding `End` token is reached.

Code:
```
If 0
Then
<<<code to execute if true>>>
Else
<<<code to execute if false>>>
End
```

A statement is any block of math to be used after the `If`. I used `1` and `0`
as to represent not just how `If` sees the equation but all control flow
commands. However, you can use a variable such as `A` or an expression like
`A>1` which would return `1` if `A` is greater than `1` and `0` if less than
`A`. I'll explain come cooler features of Grammer's `If` interpretation in the
next major section.


### While loops
### Repeat loops
### For loops
### Pause If

## Labels and Subroutines

### Lbl
### Return
### Goto
### ▶Nom(
### Line Jumping With ln(
### prgm
#### Passing Parameters
### Asm(
### AsmPrgm

## Others
### Pause
### expr(
### Interrupts
### Execute a line of code
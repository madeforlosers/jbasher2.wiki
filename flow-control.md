there are 2 commands for flow control

# if statement

the `if <number|compare1> [==|!=|<|>|>=|<=] <number|compare2>` command is pretty self explanatory. if the given expression is false, it skips until `endif` is mentioned.

example:

```
if 5 < 3
output "this will not output"
endif
if 5 > 3
output "this will output"
endif
```

# while statement

the syntax is exactly the same as the if statement, but "if" is replaced with "while".

example:

```
create x with type number
set 0 to x
while x < 5
add 1 to x
set that to x
output x
endwhile
```
(this will output numbers 1 thru 5)
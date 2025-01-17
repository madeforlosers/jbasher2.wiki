
Numbers and math are a main focus in jBasher2.

# spawning and the `that` variable

There is a built-in variable called `that` that stores any number spawned from math instructions or the `spawn` command. 

The `spawn <any|item>` will set `item` to the `that` variable to be used.

Example:

```
spawn 5
output that
```
(outputs "5")

As stated before, arithmetic instructions will do this too with its result. 

# arithmetic

## addition
you add by doing `add <number1|number2> by <number1|number2>`. it spawns the result of `number1`+`number2`.

## subtraction
you subtract by doing `subtract <number1|number2> by <number1|number2>`. it spawns the result of `number1`-`number2`.

## multiplication
you multiply by doing `multiply <number1|number2> by <number1|number2>`. it spawns the result of `number1`*`number2`.

## division 
you divide by doing `divide <number1|number2> by <number1|number2>`. it spawns the result of `number1`/`number2`.

## modulo
you modulo by doing `modulo <number1|number2> by <number1|number2>`. it spawns the result of `number1`%`number2`.

here is an example of all of these instructions:

```
spawn 10
add that by 12
subtract that by 2
multiply that by 3
divide that by 10
modulo that by 3
output that
```
(outputs 1)
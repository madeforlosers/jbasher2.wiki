variables are crucial for programs in jBasher2. 

# creating
## numbers, strings, and lists
you can create them with the instruction `create <variable|name> with type [number|string|list]`
this creates a variable with the name `name` and is null.


# setting, changing, and accessing
## numbers, strings, and lists
the `set <number,string,list|item> to <variable|var>` will set the contents of the variable `var` to `item`.


## lists
### pushing
you can push to a list by doing `push <number|item> to <list|listName>` and `set that to <list|listName>`. 

the `push` instruction does NOT manipulate the list itself, instead it makes a copy. That is why you have to set "that" to the list to properly push the item.

### replacing
you can replace data in a list by doing `change item in <list|listName> at index <number|index> to <number|newItem>`.

due to some freaked javascript, this DOES manipulate the list itself. 

### accessing
you can spawn an item (given its index) from a list by using `get item from <list|name> at <number|index>`

you can spawn the index of an item in a list by using `get location of <number|item> inside <list|listName>`




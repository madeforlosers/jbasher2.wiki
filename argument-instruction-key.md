# argument instruction key

a key is needed to understand what goes where when it comes to a command.

where an argument is supposed to go in a command, there will be a 'placeholder' to describe the argument type and the name of the argument. 

the placeholder is like this: `<type|name>`. 

if multiple types are accepted, they will be separated with commas (or will be replaced by "any" if all types are accepted).

for certain optional keywords in a command, they will be in brackets and separated by lines if needed. like this: `[keyword1|keyword2|keyword3]

here is a full example for the placeholder:

```
output [type|inline] <any|data>
```

(this outputs `data` to the console, optionally the type of it or inline)
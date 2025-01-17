# outputting

there's a single command for outputting to the console: `output [type|inline] <any|data>`

|optional keyword|what it does|
|-|-|
|`type`|outputs the type of `data`|
|`inline`|outputs `data` inline in the console|

example:

```
output 5
output "hello"
output inline " world!"
output type "testing"
```
output:

```
5
hello world!
string
```
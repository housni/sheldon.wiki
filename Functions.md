# Returning values from functions
## Returning String
Bash functions only allow you to return integer values that act as the 'exit status' for that function.
To overcome this, Sheldon does things a little differently. If you want to assign the result of that function to a variable, you must pass that variable as the first argument into that function but prefixed with `=`. This is called a `return key`. An example might explain better:

```shell
use Sheldon::Util::String as String

declare CAST
$String::join =CAST '/' Raj Howard Sheldon Leonard
echo "$CAST" # Yields 'Raj/Howard/Sheldon/Leonard'
```

The `join()` function takes in 3 arguments:

1. The return key prefixed with `=`.
2. The glue that joins the strings together.
3. The string to join with `$2`. You can provide as many arguments as you want. I have provided the 4 names of the main cast members of The Big Bang Theory.

`join()` will combine the strings separated by the character in $2.

We have 4 strings: `Raj`, `Howard`, `Sheldon` and `Leonard`.
Our separator is `/`.
`=NAME` is our return key. Note that it's prefixed with a `=`.

The function `join()` will process the arguments and join the string and then assign the result to the variable `$NAME` (minus the `=`). It does this by calling the `_assign()` function located in [meemaw.sh](https://github.com/housni/Sheldon/blob/master/meemaw.sh).
Therefore, `$NAME` will now contain the result of `join()`, which would be `Raj/Howard/Sheldon/Leonard`.
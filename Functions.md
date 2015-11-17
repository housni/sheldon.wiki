# Array
Location: https://github.com/housni/Sheldon/blob/master/util/Array.sh
## Functions
### first
Gets the first element in a numerically indexed array.

**Arguments**
* `$1` (string) - The return key prefixed with `=`.
* `$2` (array) - The array to use.

**Usage**

```shell
    use Sheldon::Util::Array as Array

    declare FIRST
    declare -a parts

    parts=( var www html )
    $Array::first =FIRST parts
    echo "The first element is: '${FIRST}'"
```

**Output**

    The first element is: 'var'


# String
# File
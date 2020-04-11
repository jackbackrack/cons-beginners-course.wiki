
# Booleans
* booleans are `true` or `false`
* booleans are used for conditions

# Relations
* simple operators that return `true` or `false`
* simplest relations is equal
  * `1 === 1` or `a === b`
* more interesting relations are `<` or `>` 
  * `1 < 2` or `a < b`
* compound relations are `!==`, `<=` and `>=`
  * `1 !== 2` -- which means not equal
  * `1 <= 2` or `a <= b` -- which means less than or equal

# Logical Combiners
* like `and` and `or` and `not`
* allow you to combine to form larger boolean expressions
  * `i < 10 and i > 5`

# More complex boolean expressions
* can combine with other arithmetic expressions
* could test if you added `j` to `i` will it exceed `n`
  * `(i + j) > n`
* can test if number is even by comparing the remainder when divided by two to zero
  * `(i % 2) == 0`

# If Statements
* drive conditional execution based on a boolean condition
* if -- `if (condition) { ... }`
  * when condition is true execute code block
* else -- `if (condition) { ... } else { ... }`
  * else can be used to alternatively execute a code block when condition is false
* else if -- `if (condition) { ... } else if (condition) { ... }`
  * can also pick off other cases with `else if`

```javascript
var x = 33.0;
if (x < 0) {
  return cube({ center: true }).scale(2);
} else if (x > 0) {
  return sphere({ center: true }).scale(4);
} else {
  return cylinder({ center: true }).scale(8);
}
```

here's a series of `if` and `else if` statements picking off values:

```javascript
var c = 1;
if (c == 0) {
  return cube({ center: true }).scale(2);
} else if (c == 1) {
  return sphere({ center: true }).scale(4);
} else if (c == -1) {
  return cylinder({ center: true }).scale(8);
}
```

# Homework
* create a variable named `a` that holds a value and use it to choose between a cube and a sphere using an `if` statement
* create two variables named `a` and `b` that hold boolean values and use them with an `and` expression to choose between a cube and a sphere using an `if` statement

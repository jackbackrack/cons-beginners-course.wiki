## syntax
* any character
* whitespace not important
* reserve words like `for`
* identifiers -- case sensitive

## expressions
* literals -- numbers and booleans and strings and characters
* variables -- with identifiers
* operators -- `/ * - +` -- like usual math
* function calls -- `f(a)`
* parentheses -- `(1 + 2) * 7`

## types
* numbers -- `1` or `1.5`
* booleans -- `true` or `false`
* characters -- `'a'`
* strings -- `"abc"`
* objects with properties -- `{size: 5, center: true}`

## statements
* variable declarations -- `var x = 1`
* assignments -- `x = 2`
* return -- `return x`

## code blocks
* statements in curly braces -- `{ var x = 1; return x; }`

## comments
* deactivates code `//`
* allows you to put notes in your code
* `/* ... */`

## functions
* name of function
* parameters
* code block
* return to exit with value
* main is one

```
define function main () {
  var i = 2;
  if (i == 1) {
    g();
  } else if (i == 2) {
    f();
  } else {
    h();
  }
  return true;
}
```

## conditionals
* booleans are `true` or `false`
* relations are `<` or `==` or `>`
  * return `true` or `false`
* logical combiners like `and` and `or` and `not`
* conditions are things that are booleans
* if -- `if (condition) { ... }`
* else -- `if (condition) { ... } else { ... }`
* else if -- `if (condition) { ... } else if (condition) { ... }`

## loops
* while -- `while (condition) { ... }`
* for -- `for (var i = 0; i < n; i = i + 1) { ... }`
  * in body `i` is bound to its value `0, 1, ..., n - 1`
* break -- to prematurely exit code

```
for (var i = 0; i < n; i = i + 1) {
  pushUp();
}
```

```
Var i = 0;
If (i < 10) {
pushUp();
I = i + 1;
pushUp();
I = i + 1;
```
```
For (var x = -1; x <= 1; x = x + 2) {
  screw-at(x);
}

screw-at(-1);
screw-at(1);

for (var x = -1; x <= 1; x = x + 2) {
  for (var y = -1; y <= 1; y = y + 2) {
    screw-at(x, y);
  }
}

screw-at(-1,-1);
screw-at(-1,1);
screw-at(1,-1);
screw-at(1,1);

[-1,1] x [-1,1]
```

```
for (var x = -1; x <= 1; x = x + 2) {
  screws-at(x);
}
```

is same as

```
var x = -1;
while (x <= 1) {
  screws-at(x);
  x = x + 2;
}
```

## arrays
* `[]` -- `var a = []`
* `[n m]` -- `var a = [n, m]`
* push -- `a.push(o)`
* union -- `union(a)`

```
var screw = cylinder(...);
var screws = [];
for (var x = -1; x <= 1; x = x + 2) {
  screws.push(screw.translate([x,0,0]));
}
return union(screws);
```

# homework

* write loop to create multiple shapes using `for` loop and `array`
* write a conditional to do something different for a particular value in loop
* redo holes with nested `for` loop and `array`
* make your own fun art with loops
* we have seen how we can accumulate shapes into arrays in a loop
* we can also use loops to accumulate values into a single number or shape

# Summing

for instance if you want to sum over all elements of an array using a for loop:

```javascript
const a = [99, 77, 55];
var sum = 0;
for (var i = 0; i < a.length; i = i + 1) {
  sum = sum + a[i];
}
```

which is the same as:

```javascript
var sum = 0;
sum = sum + a[0];
sum = sum + a[1];
sum = sum + a[2];
```

which results in `99 + 77 + 55`

## Accumulating into a Shape

Suppose we only have a union that takes two arguments.  We can build a union that takes an array of shapes by repeatedly calling the binary union function.  For example:

```javascript
const a = [cube(4), sphere(5), cylinder({r: 3, h: 6])];
var shape = a[0];
for (var i = 0; i < a.length; i = i + 1) {
  shape = union(shape, a[i]);
}
```

which is the same as:

```javascript
var shape = a[0];
shape = union(shape, a[1]);
shape = union(shape, a[2]);
```

which results in `union(union(a[0], a[1]),a[2])`

Now we can turn this into a function to make it more reusable as follows:

```javascript
function unionAll (a) {
  var shape = a[0];
  for (var i = 0; i < a.length; i = i + 1) {
    shape = union(shape, a[i]);
  }
  return shape;
}
const shapes = [cube(4), sphere(5), cylinder({r: 3, h: 6])];
var shape = unionAll(shapes);
```

# Homework
* write a skyscraper function
  * builds building by stacking containers
  * takes a parameter of number of containers, dimensions and thickness of container
  * use `stackZ` and a loop and a variable to incrementally stack containers
* write a skyscraper function that 
  * takes shapes in an array
  * stacks them using `stackZ`
* write a `stackAllZ` that `stackZ`'s an array of shapes 
  * rewrite skyscraper in terms of it

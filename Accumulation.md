# Accumulation
* we have seen how we can accumulate shapes into arrays in a loop
* we can also use loops to accumulate values into a single number or shape

for instance if you want to sum over all elements of an array using a for loop:

```javascript
var a = [99, 77, 55];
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

# Homework
* write a skyscraper function
  * builds building by stacking containers
  * takes a parameter of number of containers, dimensions and thickness of container
  * use stackZ and a loop and a variable to incrementally stack containers
* write a skyscraper function that 
  * takes shapes in an array
  * stacks them using stackZ

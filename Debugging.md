What happens when things don't go as you expect?

# Simplicity

* start with the simplest code
* reduce your code to the simplest form and print
* divide and conquer

# Colors

* can set color of individual shapes to debug assembly

```javascript
const s = color("Red",sphere({ center: true }));
const c = color("Blue",cube({ center: true })).scale(1.4);
return union(s, c);
```
# Checking for overlaps

* can view intersections of shapes

```javascript
const b1 = cube({ center: true }).scale([4, 5, 1]);
const b2 = cube({ center: true }).scale([1, 4, 5]);
return intersect(b1, b2);
```

# Printing Out to Console

* can print out to console

  * in chrome View> Developer> Developer Tools
  * your code write: `console.log(5 + 6);`

# Homework
* try setting colors
* try printing to console in chrome
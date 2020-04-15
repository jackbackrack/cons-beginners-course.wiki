We introduce a methodology for construction shapes manufacturable out of plates such as metal plates or plywood. We start by creating a rectangular plate in the xy plane:

```javascript
const p = cube({ center: true }).scale([4, 8, 1]);
return p;
```

From there we can rotate the plates into correct planes:

```javascript
const p1 = cube({ center: true }).scale([4, 8, 1]);
const p2 = cube({ center: true }).scale([4, 8, 1]).rotateX(90);
return [p1, p2];
```

Now we've seen how to stack shapes but another important shape composition function is alignment.  For instance, we can align the minimum Z value of one shape to be the same as the other:

```javascript
function alignMinZ (s1, s2) {
  const b1 = s1.getBounds();
  const b2 = s2.getBounds();
  const del21 = b2[0].z - b1[0].z;
  return s1.translate([0, 0, del21]);
}  
function main () {
  const p1 = cube({ center: true }).scale([4, 8, 1]);
  const p2 = cube({ center: true }).scale([4, 8, 1]).rotateX(90);
  return [p1, alignMinZ(p2, p1)];
}  
```

You could write `alignMinX`, `alignMinY`, and `alignMinZ` but we can do it all with one function.  In order to do this we need to introduce vector indexing operations that allow you to pick off vector elements by index:

```javascript
function setVecIdx (v, idx, n) {
  if (idx === 0) {
    return {x:   n, y: v.y, z: v.z};
  } else if (idx === 1) {
    return {x: v.x, y:   n, z: v.z};
  } else {
    return {x: v.x, y: v.y, z:   n};
  }
}

function getVecIdx (v, idx) {
  if (idx === 0) {
    return v.x;
  } else if (idx === 1) {
    return v.y;
  } else {
    return v.z;
  }
}

function vecToArray (v) {
  return [v.x, v.y, v.z];
}

function alignMinIdx (s1, s2, idx) {
  const b1 = s1.getBounds();
  const b2 = s2.getBounds();
  const del21 = getVecIdx(b2[0], idx) - getVecIdx(b1[0], idx);
  const v0 = {x: 0, y: 0, z: 0};
  const vdel21 = setVecIdx(v0, idx, del21);
  return s1.translate(vecToArray(vdel21));
}  

function main () {
  const p1 = cube({ center: true }).scale([4, 8, 1]);
  const p2 = cube({ center: true }).scale([4, 8, 1]).rotateX(90);
  return [p1, alignMinIdx(p2, p1, 2)];
}
```

Now you can still write helper functions to make the interface more intuitive, but the underlying implementation is much simpler:

```javascript
function alignMinX (s1, s2) { return alignMinIdx(s1, s2, 0); }
function alignMinY (s1, s2) { return alignMinIdx(s1, s2, 1); }
function alignMinZ (s1, s2) { return alignMinIdx(s1, s2, 2); }
```

# Homework
* create `alignMaxIdx`
* make a 4x4x4x1 cube box with one 4x4x1 piece and alignment
* make thickness `t` a `const` and set it to something other than `1`
* create `alignMinIdx` which takes and returns an array of shapes
* could you generalize `alignMinIdx` and `alignMaxIdx` to handle both min and max?
* Creating Plates and Constructions out of Plates

```javascript
const p = cube({ center: true }).scale([4, 8, 1]);
return p;
```

```javascript
const p1 = cube({ center: true }).scale([4, 8, 1]);
const p2 = cube({ center: true }).scale([4, 8, 1]).rotateX(90);
return [p1, p2];
```

* Alignment of plates 

```javascript
function alignMinZ (s1, s2) {
  const b1 = s1.getBounds();
  const b2 = s2.getBounds();
  const del12 = b1[0].z - b2[0].z;
  if (del12 < 0.0) {
    return [s1, s2.translate([0, 0, del12])];
  } else {
    return [s1.translate([0, 0, -1.0 * del12]), b2];
  }
}  
function main () {
  const p1 = cube({ center: true }).scale([4, 8, 1]);
  const p2 = cube({ center: true }).scale([4, 8, 1]).rotateX(90);
  return alignMinZ(p1, p2);
}  
```

* Generalization

  * introduce indexing vector operations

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
  const del12 = getVecIdx(b1[0], idx) - getVecIdx(b2[0], idx);
  const v0 = {x: 0, y: 0, z: 0};
  const vdel12 = setVecIdx(v0, idx, del12);
  return s2.translate(vecToArray(vdel12));
}  

function main () {
  const p1 = cube({ center: true }).scale([4, 8, 1]);
  const p2 = cube({ center: true }).scale([4, 8, 1]).rotateX(90);
  return [p1, alignMinIdx(p1, p2, 2)];
}
```

# Homework
* create alignMaxIdx
* make a 4x4x4x1 cube box with one 4x4x1 piece and alignment
* create alignMinIdx which takes an array of shapes
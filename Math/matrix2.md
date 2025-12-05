# Matrix2

Represents a 2x2 matrix.

A Note on Row-Major and Column-Major Ordering:

The constructor and Matrix2#set method take arguments in
row-major
order, while internally they are stored in the Matrix2#elements array in column-major order.
This means that calling:

will result in the elements array containing:

and internally all calculations are performed using column-major ordering.
However, as the actual ordering makes no difference mathematically and
most people are used to thinking about matrices in row-major order, the
three.js documentation shows matrices in row-major order. Just bear in
mind that if you are reading the source code, you'll have to take the
transpose of any matrices outlined here to make sense of the calculations.

Constructs a new 2x2 matrix. The arguments are supposed to be
in row-major order. If no arguments are provided, the constructor
initializes the matrix as an identity matrix.

1-1 matrix element.

1-2 matrix element.

2-1 matrix element.

2-2 matrix element.

A column-major list of matrix values.

This flag can be used for type testing.

Default is true.

Sets the elements of the matrix from the given array.

The matrix elements in column-major order.

Index of the first element in the array.

Default is 0.

Sets this matrix to the 2x2 identity matrix.

Sets the elements of the matrix.The arguments are supposed to be
in row-major order.

1-1 matrix element.

1-2 matrix element.

2-1 matrix element.

2-2 matrix element.

src/math/Matrix2.js

```javascript
m.elements = [ 11, 21,
               12, 22 ];
```

```javascript
const m = new THREE.Matrix2();
m.set( 11, 12,
       21, 22 );
```


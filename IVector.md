```typescript
IVector extends IArray
```

`IVector` is a container that extends array. This interface extends [`IArray`](./IVectorOperator) allowing this container to be treated as an array, but with extra functionality that assume the array is a vector.

###Methods
| Method                         | Description                                                       |
|--------------------------------|-------------------------------------------------------------------|
| `add(vector: IArray): IVector` | Finds the vector to move the first by the second given amount.    |
| `as(func: IFunction): IVector` | Calls func for each element of the vector, inserting the return value into a new vector at the corrisponding location |
| `inverse(): IVector`           | Finds the inverse of the vector.                                  |
| `size(): number`               | Finds the length of the vector.                                   |
| `to(vector: IArray): IVector`  | Finds the vector from the first, to the second given vector.      |
| `unit(): IVector`              | Normalises the vector, returning a unit vector with a size of 1. This is the same as `size.of(1)`. |

###Actions

| Action                                   | Description                                                |
|------------------------------------------|------------------------------------------------------------|
| `angle.with(vector: IArray):  IVector`   | Calculates the angle between the two vectors given.        |
| `reflect.across(normal: IArray):  IVector` | Calculates the reflected vector for the given normal. The vector will point in the opposite direction, away from an imaginary face. |
| `cross.with(vector: IArray):  IVector`   | Calculates the cross product for the two vectors given.    |
| `dot.with(vector: IArray): number`       | Calculates the dot product for the two vectors given.      |
| `interpolate.to(vector: IArray): IInterpolation` | Returns an interpolator for the given vectors.     |
| `project.along(normal: IArray): IVector` | Returns the projection of the vector onto the normal.      |
| `project.plane(normal: IArray): IVector` | Returns the rejection of the vector onto the plane normal. |
| `size.of(length: number): IVector`       | Returns a vector of the given length pointing in the same direction. |
| `size.by(factor: number): IVector`       | Returns a vector whose size is multiplied by the factor.   |
| `size.at.least(length: number): IVector` | Returns a vector whose size is no shorter than length.     |
| `size.at.most(length: number): IVector`  | Returns a vector whose size is no longer than length.      |

###Example

```typescript
var v: Vector.IVector = Vector.from(2, 1, 4).as(v => v + 1); //[3, 2, 5]
var l: number = v.size();                        //size approximately 6.164
var inverse: number[] = v.inverse();                         //[-3, -2, -5]
var v1: Vector.IVector = v.size.by(2);                       //[4, 2, 8]
var v2: Vector.IVector = Vector.from(2, 1, 4).to(2, 0, 5);   //[0, -1, 1]
var v3: Vector.IVector = Vector.from(2, 1, 4).add(2, 0, 5);  //[4, 1, 9]
```
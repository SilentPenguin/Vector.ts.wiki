```typescript
IVector extends Array<number>, IVectorOperator
```

`IVector` is a container that extends array. This interface extends [`IVectorOperator`](./IVectorOperator) allowing element actions to be performed on a single vector. This container can be treated as an array, but includes extra functionality that assume the array is a vector.

###Properties
| Property           | Description                                                       |
|--------------------|-------------------------------------------------------------------|
| `inverse: IVector` | Finds the inverse of the vector.                                  |
| `size: number`     | Finds the length of the vector.                                   |
| `unit: IVector`    | Normalises the vector, returning a unit vector with a size of 1.  |

###Methods
| Method                         | Description                                                       |
|--------------------------------|-------------------------------------------------------------------|
| `to(func: IFunction): IVector` | Calls func for each element of the vector, inserting the return value into a new vector at the corrisponding location |

###Example

```typescript
var v: Vector.IVector = Vector.from(2, 1, 4).to(v => v + 1); //[3, 2, 5]
var l: number = v.size; //size approximately 6.164
var inverse: number[] = v.inverse; //[-3, -2, -5]
```
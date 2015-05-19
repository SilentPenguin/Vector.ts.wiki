`IVectorContainer` is a container for one or more vectors. This container allows element mathematics for the contained items to be performed.

###Methods
| Method                         | Description                                                       |
|--------------------------------|-------------------------------------------------------------------|
| `as(func: IFunction): IVector` | Calls func for each element of the vector, inserting the return value into a new vector at the corrisponding location |

###Example

```typescript
var v1: number[] = [2, 1, 4],
    v2: number[] = [3, 2, 5];
var v: Vector.IVector = Vector.from(v1).with(v2).as((v1, v2) => v1 + v2); //[5, 3, 9]
```
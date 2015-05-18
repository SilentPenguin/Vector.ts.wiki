```typescript
IPairOperator extends IVectorOperator
```

`IPairOperator` is a special container for two vectors. This container allows element mathematics for the contained items to be performed, along with special functions only applicable to two elements.

###Methods
| Method                         | Description                                                       |
|--------------------------------|-------------------------------------------------------------------|
| `dot(): number`                | Calculates the dot product for the two vectors given.             |
| `distance(): number`           | Calculates the distance the points defined by the two vectors.    |
| `cross(): IVector`             | Calculates the cross product for the two vectors given.           |
| `to(func: IFunction): IVector` | Calls func for each element of the vector, inserting the return value into a new vector at the corrisponding location |

###Example

```typescript
var v1: number[] = [2, 1, 4],
    v2: number[] = [3, 2, 5];
var d: number = Vector.from(v1, v2).dot(); //[5, 3, 9]
```
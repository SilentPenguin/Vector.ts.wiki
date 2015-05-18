### From Array

```typescript
Vector.from(vector: IArray) : IVector
```

Clones the vector into an [`IVector`](./IVector).

```typescript
Vector.from([2, 1, 4]); //[2, 1, 4]
```

### From Arguments

```typescript
Vector.from(x: number, y: number, ...rest: number[]) : IVector
```

Clones the items into an [`IVector`](./IVector).

```typescript
Vector.from(2, 1, 4).to(v => v + 1); //[3, 2, 5]
```

### From Pair

```typescript
from(v1: IArray, v2: IArray): IPairOperator;
```

Converts the two arrays into an [`IPairOperator`](./IPairOperator). IPairOperator reveals functions that are not possible with more arrays.

```typescript
var v1: number[] = [2, 1, 4],
    v2: number[] = [2, 1, 4];
Vector.from(v1, v2).to((v1, v2) => v1 + v2); //[4, 2, 8]
```

### From Arrays

```typescript
from(v1: IArray, v2: IArray, ...rest: IArray[]): IVectorOperator;
```

Converts the two arrays into a [`IVectorOperator`](./IVectorOperator). IPairOperator reveals functions that are not possible with more arrays.

```typescript
var v1: number[] = [2, 1, 4],
    v2: number[] = [2, 1, 4],
    v3: number[] = [4, 5, 1];
Vector.from(v1, v2, v3).to((v1, v2) => v1 + v2 + v3); //[8, 7, 9]
```

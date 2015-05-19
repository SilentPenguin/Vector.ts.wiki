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

### From With

```typescript
from(v1: IArray).with(IArray, ...rest: IArray[]): IVectorContainer;
```

Converts the two arrays into a [`IVectorOperator`](./IVectorContainer).

```typescript
var v1: number[] = [2, 1, 4],
    v2: number[] = [2, 1, 4],
    v3: number[] = [4, 5, 1];
Vector.from(v1).with(v2).with(v3).as((v1, v2) => v1 + v2 + v3); //[8, 7, 9]
```

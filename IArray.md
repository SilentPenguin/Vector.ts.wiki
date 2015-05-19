```typescript
IArray extends Array<number>
```

`IArray` is the basic type of vector, all [`IVector`](./IVector) results are IArrays, and may be treated as arrays. Similarly, all functions accept `IArray`, meaning that arrays and vectors are interchangeable.

Methods which accept `IArray` can also accept a parameter list of number values in the place of an array.
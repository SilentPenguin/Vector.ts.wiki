```typescript
IArray extends Array<number>
```

`IArray` is the basic type of vector, all [`IVector`](./IVector) results are IArrays, and may be treated as arrays. Similarly, all functions accept `IArray`, meaning that arrays and vectors are interchangeable.

Methods which accept an `IArray` can also accept a parameter list of values in it's place.
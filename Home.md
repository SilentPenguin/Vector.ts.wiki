## Using Vector.ts

### Including

To access Vector.ts, you just need to include [Query.ts](/SilentPenguin/Vector.ts/blob/master/Vector.ts/Vector.ts) somewhere into your project.

Then you can easily import it into your typescript code as required, and reference it in your pages in the normal way.

### Getting Started

Vector.ts is primarily accessed using the [```from```](./From) function, exported in the Vector namespace. This function will accept various types of items, and then return an [`IVector`](./IVector), [`IPairContainer`](./IPairContainer) or [`IVectorContainer`](./IVectorOperator) as a result.

The returned interfaces then reveal methods that be used to calculate a new vector, or return a property.

```typescript
var v1: number[] = [1, 2, 3],
    v2: number[] = [4, 5, 6],
    vr: number[] = Vector.from(v1, v2).dot();
```

```typescript
var v1: number[] = [1, 2, 3],
    v2: number[] = [4, 5, 6],
    vr: number[] = Vector.from(v1, v2).to((v1, v2) => v1 + v2);
```

Throughout the documentation, examples like those above are given for functions, and the result of an operation is shown as an array.

## How Vector.ts Works

The principle of Vector.ts is simple, a function can be passed to an operator, where the function will be called for each corresponding element in each array. the result of the function is then simply inserted into a new array. This allows for a lot of element wise operations, and means that code to perform an action is written clearly and concisely.

Each action returns a prototype that enables the vector to be treated as an array, with additional actions added to allow for the retrieval of the magnitude of a vector, or a normalised version.
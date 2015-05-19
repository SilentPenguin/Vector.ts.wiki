`IInterpolation` is an object for evaluating linear interpolations of vectors.

### Methods

| Method                       | Description                                                             |
|------------------------------|-------------------------------------------------------------------------|
| `at(time: number): IVector`  | Returns the vector position for the interpolation between the two vectors provided, for a given value of time. Unless set, time should be in the range 0 - 1. |
| `by(delta: number): IVector` | Returns a vector from the start which is delta units closer to the end. |
| `end(time: number): IInterpolation` | Sets the upper limit for the value of time in `at(time: number)`.|
| `start(time: number): IInterpolation` | Sets the lower limit for the value of time in `at(time: number)`. |
| `take(time: number): IInterpolation` | Sets the upper limit for the value of time relative to the lower limit. |

### Example

```typescript
var v1 = [1, 2, 3];
var v2 = [3, 1, 1];
//point returned by at is halfway between v1 and v2, ie [2, 2, 2]
var result = Vector.from(v1).interpolate.to(v2).start(2).end(6).at(4);
//returns the same result as the previous line
var result = Vector.from(v1).interpolate.to(v2).start(2).take(4).at(4);
//point is 1 unit closer to v2
var result = Vector.from(v1).interpolate.to(v2).by(1);
```
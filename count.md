Count number of true booleans.

> Can be used to implement one-hot / one-cold detector.

<br>

```javascript
count([a], [b], [c], [d], [e], [f], [g], [h])
// a: 1st boolean
// b: 2nd boolean
// c: 3rd boolean
// d: 4th boolean
// e: 5th boolean
// f: 6th boolean
// g: 7th boolean
// h: 8th boolean
```

```javascript
const xboolean = require('extra-boolean');

xboolean.count(true, true);
// → 2         ^     ^

xboolean.count(true, false);
// → 1         ^

xboolean.count(true, true, true, false);
// → 3         ^     ^     ^

xboolean.count(false, true, false, false);
// → 1                ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

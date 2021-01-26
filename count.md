Count no. of true values.
[:running:] [:vhs:] [:package:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]
> Can be used to implement one-hot / one-cold detector.

<br>

```java
boolean.count(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
const boolean = require('extra-boolean');

boolean.count(true, true);
// 2

boolean.count(true, false);
// 1

boolean.count(true, true, true, false);
// 3           ^     ^     ^

boolean.count(false, true, false, false);
// 1                  ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[:running:]: https://npm.runkit.com/@extra-boolean/xor
[:package:]: https://www.npmjs.com/package/@extra-boolean/xor
[:moon:]: https://www.npmjs.com/package/@extra-boolean/xor.min
[:ledger:]: https://unpkg.com/@extra-boolean/xor/
[:newspaper:]: https://nodef.github.io/extra-boolean/io/github/nodef/boolean.html#count(boolean,boolean)
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/count

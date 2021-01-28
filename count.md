Count no. of true values.

<br>

```java
boolean.count(a, b, ... [:package:] [:smiley_cat:] [:running:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]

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

[:vhs:]: https://github.com/nodef/extra-boolean/wiki/:vhs:
[:package:]: https://www.npmjs.com/package/extra-boolean
[:smiley_cat:]: https://www.npmjs.com/package/extra-boolean
[:running:]: https://npm.runkit.com/extra-boolean
[:moon:]: https://www.npmjs.com/package/extra-boolean.min
[:ledger:]: https://unpkg.com/extra-boolean/
[:newspaper:]: https://nodef.github.io/extra-boolean/
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/

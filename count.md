Count no. of true values. [:package:] [:smiley_cat:] [:running:] [:moon:] [:scroll:] [:newspaper:] [:blue_book:]

<br>

```javascript
boolean.count([a], [b], [c], [d], [e], [f], [g], [h]);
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
[:ledger:]: https://unpkg.com/extra-boolean/
[:newspaper:]: https://nodef.github.io/extra-boolean/
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/
[:package:]: https://www.npmjs.com/package/@extra-boolean/count
[:smiley_cat:]: https://www.npmjs.com/package/@extra-boolean/count
[:running:]: https://npm.runkit.com/@extra-boolean/count
[:moon:]: https://www.npmjs.com/package/@extra-boolean/count.min
[:scroll:]: https://unpkg.com/@extra-boolean/count/

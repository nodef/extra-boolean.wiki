Counts no. of true values.
[:package:](https://www.npmjs.com/package/@extra-boolean/count)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/count)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/count.min)
[:scroll:](https://unpkg.com/@extra-boolean/count/)
[:newspaper:](https://nodef.github.io/extra-boolean/)
[:blue_book:](https://github.com/nodef/extra-boolean/wiki/)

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
const {count} = require("extra-boolean");

count(true, true);
// 2

count(true, false);
// 1

count(true, true, true, false);
// 3           ^     ^     ^

count(false, true, false, false);
// 1                  ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

Counts no. of true values.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-boolean/count),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-boolean),
🏃 [RunKit](https://npm.runkit.com/@extra-boolean/count),
🌔 [Minified](https://www.npmjs.com/package/@extra-boolean/count.min),
📜 [Files](https://unpkg.com/@extra-boolean/count/),
📰 [JSDoc](https://nodef.github.io/extra-boolean/),
📘 [Wiki](https://github.com/nodef/extra-boolean/wiki/).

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

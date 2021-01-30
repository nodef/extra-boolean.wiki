Check if ith value is true. [:package:] [:smiley_cat:] [:running:] [:moon:] [:scroll:] [:newspaper:] [:blue_book:]

<br>

```javascript
boolean.select(i, [a], [b], [c], [d], [e], [f], [g], [h]);
// i: index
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

boolean.select(0, true, false);
// true            ^

boolean.select(1, true, false);
// false                  ^

boolean.select(1, true, true, false, false);
// true                  ^

boolean.select(2, true, true, false, false);
// false                        ^
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)

[:vhs:]: https://github.com/nodef/extra-boolean/wiki/:vhs:
[:ledger:]: https://unpkg.com/extra-boolean/
[:newspaper:]: https://nodef.github.io/extra-boolean/
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/
[:package:]: https://www.npmjs.com/package/@extra-boolean/select
[:smiley_cat:]: https://www.npmjs.com/package/@extra-boolean/select
[:running:]: https://npm.runkit.com/@extra-boolean/select
[:moon:]: https://www.npmjs.com/package/@extra-boolean/select.min
[:scroll:]: https://unpkg.com/@extra-boolean/select/

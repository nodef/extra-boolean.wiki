Check if ith value is true.
[:running:] [:vhs:] [:package:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]

<br>

```java
boolean.select(i, a, b, ...)
// i: index
// a: 1st boolean
// b: 2nd boolean
```

```java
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

[:running:]: https://npm.runkit.com/@extra-boolean/xor
[:package:]: https://www.npmjs.com/package/@extra-boolean/xor
[:moon:]: https://www.npmjs.com/package/@extra-boolean/xor.min
[:ledger:]: https://unpkg.com/@extra-boolean/xor/
[:newspaper:]: https://nodef.github.io/extra-boolean/io/github/nodef/boolean.html#select(int,boolean,boolean)
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/select

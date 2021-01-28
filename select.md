Check if ith value is true.

<br>

```java
boolean.select(i, a, b, ... [:package:] [:smiley_cat:] [:running:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]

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

[:vhs:]: https://github.com/nodef/extra-boolean/wiki/:vhs:
[:package:]: https://www.npmjs.com/package/extra-boolean
[:smiley_cat:]: https://www.npmjs.com/package/extra-boolean
[:running:]: https://npm.runkit.com/extra-boolean
[:moon:]: https://www.npmjs.com/package/extra-boolean.min
[:ledger:]: https://unpkg.com/extra-boolean/
[:newspaper:]: https://nodef.github.io/extra-boolean/
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/

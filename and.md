Check if all values are true.
[:running:] [:vhs:] [:package:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]
> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```java
boolean.and(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```java
const boolean = require('extra-boolean');

boolean.and(true, true);
// true

boolean.and(true, false);
// false

boolean.and(true, true, true, true);
// true

boolean.and(true, false, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [AND gate](https://en.wikipedia.org/wiki/AND_gate)
- [Logical conjunction](https://en.wikipedia.org/wiki/Logical_conjunction)

[:running:]: https://npm.runkit.com/@extra-boolean/xor
[:package:]: https://www.npmjs.com/package/@extra-boolean/xor
[:moon:]: https://www.npmjs.com/package/@extra-boolean/xor.min
[:ledger:]: https://unpkg.com/@extra-boolean/xor/
[:newspaper:]: https://nodef.github.io/extra-boolean/io/github/nodef/boolean.html#and(boolean,boolean)
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/and

[and]: https://github.com/nodef/extra-boolean/wiki/and
[or]: https://github.com/nodef/extra-boolean/wiki/or
[not]: https://github.com/nodef/extra-boolean/wiki/not
[xor]: https://github.com/nodef/extra-boolean/wiki/xor
[nand]: https://github.com/nodef/extra-boolean/wiki/nand

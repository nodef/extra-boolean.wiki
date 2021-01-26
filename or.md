Check if any value is true.
[:running:] [:vhs:] [:package:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]
> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```java
boolean.or(a, b, ...);
// a: 1st boolean
// b: 2nd boolean
```

```java
const boolean = require('extra-boolean');

boolean.or(true, false);
// true

boolean.or(false, false);
// false

boolean.or(false, true, false, true);
// true

boolean.or(false, false, false, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [OR gate](https://en.wikipedia.org/wiki/OR_gate)
- [Logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction)

[:running:]: https://npm.runkit.com/@extra-boolean/xor
[:package:]: https://www.npmjs.com/package/@extra-boolean/xor
[:moon:]: https://www.npmjs.com/package/@extra-boolean/xor.min
[:ledger:]: https://unpkg.com/@extra-boolean/xor/
[:newspaper:]: https://nodef.github.io/extra-boolean/io/github/nodef/boolean.html#or(boolean,boolean)
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/or

[and]: https://github.com/nodef/extra-boolean/wiki/and
[or]: https://github.com/nodef/extra-boolean/wiki/or
[not]: https://github.com/nodef/extra-boolean/wiki/not
[xor]: https://github.com/nodef/extra-boolean/wiki/xor
[nor]: https://github.com/nodef/extra-boolean/wiki/nor

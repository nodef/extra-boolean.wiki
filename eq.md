Check if antecedent ⇔ consequent (x ⇔ y).
[:running:] [:vhs:] [:package:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]
> Similar: [imply], [eq].

<br>

```java
boolean.eq(a, b)
// a: antecedent
// b: consequent
```

```java
const boolean = require('extra-boolean');

boolean.eq(false, false);
// true

boolean.eq(true, true);
// true

boolean.eq(false, true);
// false

boolean.eq(true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)
- [Logical biconditional]: https://en.wikipedia.org/wiki/Logical_biconditional
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[:running:]: https://npm.runkit.com/@extra-boolean/xor
[:package:]: https://www.npmjs.com/package/@extra-boolean/xor
[:moon:]: https://www.npmjs.com/package/@extra-boolean/xor.min
[:ledger:]: https://unpkg.com/@extra-boolean/xor/
[:newspaper:]: https://nodef.github.io/extra-boolean/io/github/nodef/boolean.html#eq(boolean,boolean)
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/eq

[imply]: https://github.com/nodef/extra-boolean/wiki/imply
[eq]: https://github.com/nodef/extra-boolean/wiki/eq

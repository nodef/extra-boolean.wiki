Check if antecedent ⇏ consequent (a ⇏ b).
[:running:] [:vhs:] [:package:] [:moon:] [:ledger:] [:newspaper:] [:blue_book:]
> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```java
boolean.nimply(a, b);
// a: antecedent
// b: consequent
```

```java
const boolean = require('extra-boolean');

boolean.nimply(true, false);
// true

boolean.nimply(true, true);
// false

boolean.nimply(false, true);
// false

boolean.nimply(false, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [NIMPLY gate](https://en.wikipedia.org/wiki/NIMPLY_gate)

[:running:]: https://npm.runkit.com/@extra-boolean/xor
[:package:]: https://www.npmjs.com/package/@extra-boolean/xor
[:moon:]: https://www.npmjs.com/package/@extra-boolean/xor.min
[:ledger:]: https://unpkg.com/@extra-boolean/xor/
[:newspaper:]: https://nodef.github.io/extra-boolean/io/github/nodef/boolean.html#nimply(boolean,boolean)
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/nimply

[imply]: https://github.com/nodef/extra-boolean/wiki/imply
[eq]: https://github.com/nodef/extra-boolean/wiki/eq
[nimply]: https://github.com/nodef/extra-boolean/wiki/nimply

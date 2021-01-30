Check if antecedent ⇔ consequent (a ⇔ b).
[:package:](https://www.npmjs.com/package/@extra-boolean/eq)
[:smiley_cat:](https://www.npmjs.com/package/@extra-boolean/eq)
[:running:](https://npm.runkit.com/@extra-boolean/eq)
[:vhs:](https://github.com/nodef/extra-boolean/wiki/:vhs:)
[:moon:](https://www.npmjs.com/package/@extra-boolean/eq.min)
[:scroll:](https://unpkg.com/@extra-boolean/eq/)
[:newspaper:](https://nodef.github.io/extra-boolean/)
[:blue_book:](https://github.com/nodef/extra-boolean/wiki/)

> Similar: [imply], [eq].

<br>

```javascript
boolean.eq(a, b);
// a: antecedent
// b: consequent
```

```javascript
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
- [Logical biconditional](https://en.wikipedia.org/wiki/Logical_biconditional)
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[imply]: https://github.com/nodef/extra-boolean/wiki/imply
[eq]: https://github.com/nodef/extra-boolean/wiki/eq

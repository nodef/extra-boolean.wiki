Check if antecedent ⇒ consequent (a ⇒ b).

<br>

```javascript
boolean.imp(a, b);
// a: antecedent
// b: consequent
```

```javascript
const boolean = require('extra-boolean');

boolean.imp(false, false);
// true

boolean.imp(false, true);
// true

boolean.imp(true, true);
// true

boolean.imp(true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [IMPLY gate](https://en.wikipedia.org/wiki/IMPLY_gate)
- [Material conditional](https://en.wikipedia.org/wiki/Material_conditional)


[imply]: https://github.com/nodef/extra-boolean/wiki/imply
[eq]: https://github.com/nodef/extra-boolean/wiki/eq
[nimply]: https://github.com/nodef/extra-boolean/wiki/nimply
[:vhs:]: https://github.com/nodef/extra-boolean/wiki/:vhs:
[:ledger:]: https://unpkg.com/extra-boolean/
[:newspaper:]: https://nodef.github.io/extra-boolean/
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/
[:package:]: https://www.npmjs.com/package/@extra-boolean/imp
[:smiley_cat:]: https://www.npmjs.com/package/@extra-boolean/imp
[:running:]: https://npm.runkit.com/@extra-boolean/imp
[:moon:]: https://www.npmjs.com/package/@extra-boolean/imp.min
[:scroll:]: https://unpkg.com/@extra-boolean/imp/

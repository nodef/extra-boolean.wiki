Checks if antecedent => consequent (x => y). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
boolean.imp(x, y);
// x: antecedent
// y: consequent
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

### references

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)

[=>]: https://en.wikipedia.org/wiki/Material_conditional
[:running:]: https://npm.runkit.com/@extra-boolean/imp
[:vhs:]: https://asciinema.org/a/337223
[:package:]: https://www.npmjs.com/package/@extra-boolean/imp
[:moon:]: https://www.npmjs.com/package/@extra-boolean/imp.min
[:ledger:]: https://unpkg.com/@extra-boolean/imp/

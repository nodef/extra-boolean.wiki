Check if all values are false. [:package:] [:smiley_cat:] [:running:] [:moon:] [:scroll:] [:newspaper:] [:blue_book:]

<br>

```javascript
boolean.nor([a], [b], [c], [d], [e], [f], [g], [h]);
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

boolean.nor(false, false);
// true

boolean.nor(true, false);
// false

boolean.nor(false, false, false, false);
// true

boolean.nor(false, false, true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [NOR gate](https://en.wikipedia.org/wiki/NOR_gate)


[and]: https://github.com/nodef/extra-boolean/wiki/and
[or]: https://github.com/nodef/extra-boolean/wiki/or
[not]: https://github.com/nodef/extra-boolean/wiki/not
[xor]: https://github.com/nodef/extra-boolean/wiki/xor
[nor]: https://github.com/nodef/extra-boolean/wiki/nor
[:vhs:]: https://github.com/nodef/extra-boolean/wiki/:vhs:
[:ledger:]: https://unpkg.com/extra-boolean/
[:newspaper:]: https://nodef.github.io/extra-boolean/
[:blue_book:]: https://github.com/nodef/extra-boolean/wiki/
[:package:]: https://www.npmjs.com/package/@extra-boolean/nor
[:smiley_cat:]: https://www.npmjs.com/package/@extra-boolean/nor
[:running:]: https://npm.runkit.com/@extra-boolean/nor
[:moon:]: https://www.npmjs.com/package/@extra-boolean/nor.min
[:scroll:]: https://unpkg.com/@extra-boolean/nor/

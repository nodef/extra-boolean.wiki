Check if odd number of booleans are true.

> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
xor([a], [b], [c], [d], [e], [f], [g], [h])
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
const xboolean = require('extra-boolean');

xboolean.xor(true, false);
// → true

xboolean.xor(true, true);
// → false

xboolean.xor(true, true, true, false);
// → true

xboolean.xor(true, true, true, true);
// → false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XOR gate](https://en.wikipedia.org/wiki/XOR_gate)
- [Exclusive or](https://en.wikipedia.org/wiki/Exclusive_or)

[xor]: https://github.com/nodef/extra-boolean/wiki/xor
[xnor]: https://github.com/nodef/extra-boolean/wiki/xnor
[and]: https://github.com/nodef/extra-boolean/wiki/and
[or]: https://github.com/nodef/extra-boolean/wiki/or
[not]: https://github.com/nodef/extra-boolean/wiki/not

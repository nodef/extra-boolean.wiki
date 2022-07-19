Check if antecedent ⇏ consequent.

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```javascript
nimply(a, b)
// a: antecedent
// b: consequent
```

```javascript
const xboolean = require('extra-boolean');

xboolean.nimply(true, false);
// → true

xboolean.nimply(true, true);
// → false

xboolean.nimply(false, true);
// → false

xboolean.nimply(false, false);
// → false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [NIMPLY gate](https://en.wikipedia.org/wiki/NIMPLY_gate)

[imply]: https://github.com/nodef/extra-boolean/wiki/imply
[nimply]: https://github.com/nodef/extra-boolean/wiki/nimply
[eq]: https://github.com/nodef/extra-boolean/wiki/eq

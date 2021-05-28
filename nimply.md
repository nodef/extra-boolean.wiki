Checks if antecedent ⇏ consequent (a ⇏ b).<br>
📦 [NPM](https://www.npmjs.com/package/@extra-boolean/nimply),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-boolean),
🏃 [RunKit](https://npm.runkit.com/@extra-boolean/nimply),
🌔 [Minified](https://www.npmjs.com/package/@extra-boolean/nimply.min),
📜 [Files](https://unpkg.com/@extra-boolean/nimply/),
📰 [JSDoc](https://nodef.github.io/extra-boolean/),
📘 [Wiki](https://github.com/nodef/extra-boolean/wiki/).

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```javascript
nimply(a, b)
// a: antecedent
// b: consequent
```

```javascript
const {nimply} = require("extra-boolean");

nimply(true, false);
// true

nimply(true, true);
// false

nimply(false, true);
// false

nimply(false, false);
// false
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

Checks if antecedent ⇎ consequent (a ⇎ b).<br>
📦 [NPM](https://www.npmjs.com/package/@extra-boolean/neq),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-boolean),
🏃 [RunKit](https://npm.runkit.com/@extra-boolean/neq),
🌔 [Minified](https://www.npmjs.com/package/@extra-boolean/neq.min),
📜 [Files](https://unpkg.com/@extra-boolean/neq/),
📰 [JSDoc](https://nodef.github.io/extra-boolean/),
📘 [Wiki](https://github.com/nodef/extra-boolean/wiki/).

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```javascript
neq(a, b)
// a: antecedent
// b: consequent
```

```javascript
const {neq} = require("extra-boolean");

neq(true, false)
// true

neq(false, true)
// true

neq(true, true)
// false

neq(false, false)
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
[neq]: https://github.com/nodef/extra-boolean/wiki/neq

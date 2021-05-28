Checks if antecedent ⇔ consequent (a ⇔ b).<br>
📦 [NPM](https://www.npmjs.com/package/@extra-boolean/eqv),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-boolean),
🏃 [RunKit](https://npm.runkit.com/@extra-boolean/eqv),
🌔 [Minified](https://www.npmjs.com/package/@extra-boolean/eqv.min),
📜 [Files](https://unpkg.com/@extra-boolean/eqv/),
📰 [JSDoc](https://nodef.github.io/extra-boolean/),
📘 [Wiki](https://github.com/nodef/extra-boolean/wiki/).

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```javascript
eqv(a, b)
// a: antecedent
// b: consequent
```

```javascript
const {eqv} = require("extra-boolean");

eqv(false, false);
// true

eqv(true, true);
// true

eqv(false, true);
// false

eqv(true, false);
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

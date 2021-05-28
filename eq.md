Checks if antecedent ⇔ consequent (a ⇔ b).<br>
📦 [NPM](https://www.npmjs.com/package/@extra-boolean/eq),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-boolean),
🏃 [RunKit](https://npm.runkit.com/@extra-boolean/eq),
🌔 [Minified](https://www.npmjs.com/package/@extra-boolean/eq.min),
📜 [Files](https://unpkg.com/@extra-boolean/eq/),
📰 [JSDoc](https://nodef.github.io/extra-boolean/),
📘 [Wiki](https://github.com/nodef/extra-boolean/wiki/).

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```javascript
eq(a, b)
// a: antecedent
// b: consequent
```

```javascript
const {eq} = require("extra-boolean");

eq(false, false);
// true

eq(true, true);
// true

eq(false, true);
// false

eq(true, false);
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

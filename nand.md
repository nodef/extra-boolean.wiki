Checks if any value is false.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-boolean/nand),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-boolean),
🏃 [RunKit](https://npm.runkit.com/@extra-boolean/nand),
🌔 [Minified](https://www.npmjs.com/package/@extra-boolean/nand.min),
📜 [Files](https://unpkg.com/@extra-boolean/nand/),
📰 [JSDoc](https://nodef.github.io/extra-boolean/),
📘 [Wiki](https://github.com/nodef/extra-boolean/wiki/).

> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
nand([a], [b], [c], [d], [e], [f], [g], [h])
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
const {nand} = require("extra-boolean");

nand(true, false);
// true

nand(true, true);
// false

nand(true, true, false, true);
// true

nand(true, true, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [NAND gate](https://en.wikipedia.org/wiki/NAND_gate)

[and]: https://github.com/nodef/extra-boolean/wiki/and
[nand]: https://github.com/nodef/extra-boolean/wiki/nand
[or]: https://github.com/nodef/extra-boolean/wiki/or
[not]: https://github.com/nodef/extra-boolean/wiki/not
[xor]: https://github.com/nodef/extra-boolean/wiki/xor

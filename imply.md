Checks if antecedent ⇒ consequent (a ⇒ b).
[:package:](https://www.npmjs.com/package/@extra-boolean/imply)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/imply)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/imply.min)
[:scroll:](https://unpkg.com/@extra-boolean/imply/)
[:newspaper:](https://nodef.github.io/extra-boolean/)
[:blue_book:](https://github.com/nodef/extra-boolean/wiki/)

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```javascript
imply(a, b)
// a: antecedent
// b: consequent
```

```javascript
const {imply} = require("extra-boolean");

imply(false, false);
// true

imply(false, true);
// true

imply(true, true);
// true

imply(true, false);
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
[nimply]: https://github.com/nodef/extra-boolean/wiki/nimply
[eq]: https://github.com/nodef/extra-boolean/wiki/eq

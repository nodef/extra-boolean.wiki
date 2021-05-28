Converts string to boolean.<br>
📦 [NPM](https://www.npmjs.com/package/@extra-boolean/parse),
😺 [GitHub](https://github.com/orgs/nodef/packages?repo_name=extra-boolean),
🏃 [RunKit](https://npm.runkit.com/@extra-boolean/parse),
🌔 [Minified](https://www.npmjs.com/package/@extra-boolean/parse.min),
📜 [Files](https://unpkg.com/@extra-boolean/parse/),
📰 [JSDoc](https://nodef.github.io/extra-boolean/),
📘 [Wiki](https://github.com/nodef/extra-boolean/wiki/).

<br>

```javascript
parse(s)
// s: a string
```

```javascript
const {parse} = require("extra-boolean");

parse("1");
parse("truthy");
parse("not off");
// true

parse("not true");
parse("inactive");
parse("disabled");
// false
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)

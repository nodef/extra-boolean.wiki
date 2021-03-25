Converts string to boolean.
[:package:](https://www.npmjs.com/package/@extra-boolean/parse)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/parse)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/parse.min)
[:scroll:](https://unpkg.com/@extra-boolean/parse/)
[:newspaper:](https://nodef.github.io/extra-boolean/)
[:blue_book:](https://github.com/nodef/extra-boolean/wiki/)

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

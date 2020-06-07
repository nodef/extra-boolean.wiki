Converts string to boolean. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
boolean.parse(s);
// s: a string
```

```javascript
const boolean = require('extra-boolean');

boolean.parse('not true');
// false

boolean.parse('inactive');
// false

boolean.parse('not off');
// true

boolean.parse('truthy');
// true
```

### references

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)

[:running:]: https://npm.runkit.com/@extra-boolean/parse
[:vhs:]: https://asciinema.org/a/337225
[:package:]: https://www.npmjs.com/package/@extra-boolean/parse
[:moon:]: https://www.npmjs.com/package/@extra-boolean/parse.min
[:ledger:]: https://unpkg.com/@extra-boolean/parse/

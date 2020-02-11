Reads a text, and converts it to a boolean value.

```javascript
boolean.parse(text);
text: text to read
// --> true if text => true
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

- [boolean: NPM](https://www.npmjs.com/package/boolean)
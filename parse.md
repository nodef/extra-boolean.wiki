Convert a string to boolean.

<br>

```javascript
parse(s)
// s: a string
```

```javascript
const xboolean = require('extra-boolean');

xboolean.parse('1');
xboolean.parse('truthy');
xboolean.parse('not off');
// → true

xboolean.parse('not true');
xboolean.parse('inactive');
xboolean.parse('disabled');
// → false
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)

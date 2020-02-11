Gets [exclusive-or] of 2 boolean values.

```javascript
boolean.xor(x, y);
x: first
y: second
// --> x XOR y
```

```javascript
const boolean = require('extra-boolean');

boolean.xor(true, true);
// false

boolean.xor(true, false);
// true
```

[exclusive-or]: https://en.wikipedia.org/wiki/Exclusive_or
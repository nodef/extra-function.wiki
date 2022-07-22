Compare two values.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function COMPARE(a, b)
// a: a value
// b: another value
```

```javascript
const {COMPARE} = require('extra-function');


COMPARE(1, 2);
// → -1

COMPARE(2, 2);
// → 0

COMPARE(3, 2);
// → 1

COMPARE('a', 'b');
// → -1
```


[ARGUMENTS]: https://github.com/nodef/extra-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-function/wiki/COMPARE

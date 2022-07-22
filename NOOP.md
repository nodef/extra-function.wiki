Do nothing.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function NOOP(...args)
// args: arguments (ignored)
```

<br>

```javascript
const {NOOP} = require('extra-function');


NOOP(1, 2);
// → undefined

NOOP('a', 'b');
// → undefined
```


[ARGUMENTS]: https://github.com/nodef/extra-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-function/wiki/COMPARE

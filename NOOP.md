Do nothing.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function NOOP(...args)
// args: arguments (ignored)
```

<br>

```javascript
const xfunction = require('extra-function');


xfunction.NOOP(1, 2);
// → undefined

xfunction.NOOP('a', 'b');
// → undefined
```


[ARGUMENTS]: https://github.com/nodef/extra-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-function/wiki/COMPARE

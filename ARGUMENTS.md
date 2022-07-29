Return the arguments passed as a array.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function ARGUMENTS(...args)
// args: arguments
```

<br>

```javascript
const xfunction = require('extra-function');


xfunction.ARGUMENTS(1, 2);
// → [1, 2]

xfunction.ARGUMENTS('a', 'b');
// → ['a', 'b']
```


[ARGUMENTS]: https://github.com/nodef/extra-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-function/wiki/COMPARE

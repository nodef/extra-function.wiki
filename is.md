Check if value is a function.

> Similar: [is], [isAsync], [isGenerator].

<br>

```javascript
function is(v)
// v: a value
```

```javascript
const xfunction = require('extra-function');


xfunction.is(Object.keys);
// → true

xfunction.is(() => 0);
// → true

xfunction.is(async () => 0);
// → true

xfunction.is(0);
// → false
```

<br>
<br>


## References

- [is-function package by Stephen Sugden](https://www.npmjs.com/package/is-function)


[is]: https://github.com/nodef/extra-function/wiki/is
[isAsync]: https://github.com/nodef/extra-function/wiki/isAsync
[isGenerator]: https://github.com/nodef/extra-function/wiki/isGenerator

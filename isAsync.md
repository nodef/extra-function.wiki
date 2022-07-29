Check if value is an async function.

> Similar: [is], [isAsync], [isGenerator].

<br>

```javascript
function isAsync(v)
// v: a value
```

```javascript
const xfunction = require('extra-function');


xfunction.isAsync(async () => 0);
// → true

xfunction.isAsync(() => 0);
// → false
```

<br>
<br>


## References

- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)
- [How to know if a function is async?](https://stackoverflow.com/questions/38508420/how-to-know-if-a-function-is-async)
- [JavaScript Detect Async Function by David Walsh](https://davidwalsh.name/javascript-detect-async-function)
- [is-async-function package by Jordan Harband](https://www.npmjs.com/package/is-async-function)
- [is-callback-function package by Charlike Mike Reagent](https://www.npmjs.com/package/is-callback-function)


[isAsync]: https://github.com/nodef/extra-function/wiki/isAsync
[is]: https://github.com/nodef/extra-function/wiki/is
[isGenerator]: https://github.com/nodef/extra-function/wiki/isGenerator

Check if value is a function.

> Similar: [is], [isAsync], [isGenerator].

<br>

```javascript
function is(v)
// v: a value
```

```javascript
const {is} = require('extra-function');


is(Object.keys);
// → true

is(() => 0);
// → true

is(async () => 0);
// → true

is(0);
// → false
```

<br>
<br>


## References

- [is-function package by Stephen Sugden](https://www.npmjs.com/package/is-function)


[is]: https://github.com/nodef/extra-function/wiki/is

Generate deferred version of a function, that executes after the current stack has cleared.

> Similar: [defer], [delay].

<br>

```javascript
function defer(x)
// x: a function
```

<br>

```javascript
const xfunction = require('extra-function');


var count = 0;
var fn = xfunction.defer(() => ++count);
fn();
fn();
// `count` incremented after 0s
// `count` incremented after 0s
```

<br>
<br>


## References

- [defer: Underscore.js documentation](https://underscorejs.org/#defer)
- [defer: Lodash documentation](https://lodash.com/docs/4.17.15#defer)


[defer]: https://github.com/nodef/extra-function/wiki/defer
[delay]: https://github.com/nodef/extra-function/wiki/delay

Generate delayed version of a function.

> Similar: [defer], [delay].

<br>

```javascript
function delay(x, t)
// x: a function
// t: delay time (ms)
```

```javascript
const xfunction = require('extra-function');


var count = 0;
var fn = xfunction.delay(() => ++count, 500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
// `count` incremented after 0.5s
// `count` incremented after 1.5s


var count = 0;
var fn = xfunction.delay(() => ++count, 500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
setTimeout(fn, 2000);
setTimeout(fn, 3000);
// `count` incremented after 0.5s
// `count` incremented after 1.5s
// `count` incremented after 2.5s
// `count` incremented after 3.5s
```

<br>
<br>


## References

- [delay: Underscore.js documentation](https://underscorejs.org/#delay)
- [delay: Lodash documentation](https://lodash.com/docs/4.17.15#delay)


[delay]: https://github.com/nodef/extra-function/wiki/delay
[defer]: https://github.com/nodef/extra-function/wiki/defer

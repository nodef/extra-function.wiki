Generate throttled version of a function.

> Alternatives: [throttle], [throttleEarly].<br>
> Similar: [throttle], [debounce].

<br>

```javascript
function throttle(x, t)
// x: a function
// t: wait time (ms)
```

```javascript
const xfunction = require('extra-function');


var count = 0;
var fn = xfunction.throttle(() => ++count, 2500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
setTimeout(fn, 2000);
// `count` incremented after 2.5s


var count = 0;
var fn = xfunction.throttle(() => ++count, 2500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
setTimeout(fn, 2000);
setTimeout(fn, 3000);
setTimeout(fn, 4000);
// `count` incremented after 2.5s
// `count` incremented after 5.5s
```

<br>
<br>


## References

- [throttle: Underscore.js documentation](https://underscorejs.org/#throttle)
- [Debouncing and Throttling Explained Through Examples by David Corbacho](https://css-tricks.com/debouncing-throttling-explained-examples/)
- [throttleit package by @component](https://www.npmjs.com/package/throttleit)
- [throttle-debounce package by Ivan Nikolić](https://www.npmjs.com/package/throttle-debounce)


[throttle]: https://github.com/nodef/extra-function/wiki/throttle
[throttleEarly]: https://github.com/nodef/extra-function/wiki/throttleEarly
[debounce]: https://github.com/nodef/extra-function/wiki/debounce

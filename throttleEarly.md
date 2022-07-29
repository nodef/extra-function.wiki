Generate leading-edge throttled version of a function.

> Alternatives: [throttle], [throttleEarly].<br>
> Similar: [throttle], [debounce].

<br>

```javascript
function throttleEarly(x, t)
// x: a function
// t: wait time (ms)
```

```javascript
const xfunction = require('extra-function');


var count = 0;
var fn = xfunction.throttleEarly(() => ++count, 2500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
setTimeout(fn, 2000);
// `count` incremented after 0s


var count = 0;
var fn = xfunction.throttleEarly(() => ++count, 2500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
setTimeout(fn, 2000);
setTimeout(fn, 3000);
setTimeout(fn, 4000);
// `count` incremented after 0s
// `count` incremented after 3s
```

<br>
<br>


## References

- [throttle: Underscore.js documentation](https://underscorejs.org/#throttle)
- [Debouncing and Throttling Explained Through Examples by David Corbacho](https://css-tricks.com/debouncing-throttling-explained-examples/)
- [throttleit package by @component](https://www.npmjs.com/package/throttleit)
- [throttle-debounce package by Ivan Nikolić](https://www.npmjs.com/package/throttle-debounce)


[throttleEarly]: https://github.com/nodef/extra-function/wiki/throttleEarly
[throttle]: https://github.com/nodef/extra-function/wiki/throttle
[debounce]: https://github.com/nodef/extra-function/wiki/debounce

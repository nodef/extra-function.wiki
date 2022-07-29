Generate debounced version of a function.

> Alternatives: [debounce], [debounceEarly].<br>
> Similar: [throttle], [debounce].

<br>

```javascript
function debounce(x, t, T)
// x: a function
// t: delay time (ms)
// T: max delay time [-1 ⇒ none]
```

```javascript
const xfunction = require('extra-function');


var count = 0;
var fn = xfunction.debounce(() => ++count, 1500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
setTimeout(fn, 2000);
setTimeout(fn, 4000);
setTimeout(fn, 5000);
// `count` incremented after 3.5s
// `count` incremented after 6.5s


var count = 0;
var fn = xfunction.debounce(() => ++count, 1500);
setTimeout(fn, 0);
setTimeout(fn, 500);
setTimeout(fn, 1000);
setTimeout(fn, 1500);
setTimeout(fn, 2000);
setTimeout(fn, 4000);
setTimeout(fn, 4500);
setTimeout(fn, 5000);
// `count` incremented after 3.5s
// `count` incremented after 6.5s


var count = 0;
var fn = xfunction.debounce(() => ++count, 1500, 3500);
setTimeout(fn, 0);
setTimeout(fn, 1000);
setTimeout(fn, 2000);
setTimeout(fn, 3000);
setTimeout(fn, 4000);
setTimeout(fn, 6000);
// `count` incremented after 3.5s
// `count` incremented after 5.5s
// `count` incremented after 7.5s
```

<br>
<br>


## References

- [debounce: Underscore.js documentation](https://underscorejs.org/#debounce)
- [Debouncing and Throttling Explained Through Examples by David Corbacho](https://css-tricks.com/debouncing-throttling-explained-examples/)
- [debounce package by @component](https://www.npmjs.com/package/debounce)
- [throttle-debounce package by Ivan Nikolić](https://www.npmjs.com/package/throttle-debounce)
- [throttleit package by @component](https://www.npmjs.com/package/throttleit)


[debounce]: https://github.com/nodef/extra-function/wiki/debounce
[debounceEarly]: https://github.com/nodef/extra-function/wiki/debounceEarly
[throttle]: https://github.com/nodef/extra-function/wiki/throttle

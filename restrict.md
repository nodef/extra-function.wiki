Generate restricted-use version of a function.

> Alternatives: [restrict], [restrictOnce], [restrictBefore], [restrictAfter].

<br>

```javascript
function restrict(x, start, end)
// x:     a function
// start: usable from
// end:   usable till (excluding) [-1 ⇒ end]
```

<br>

```javascript
const xfunction = require('extra-function');


var sum = 0;
var add = (x: number) => sum += x;
var fn  = xfunction.restrict(add, 0, 4);
for (var i=0; i<10; ++i)
  fn(i);
sum;  // 0 + 1 + 2 + 3
// → 6


var sum = 0;
var add = (x: number) => sum += x;
var fn  = xfunction.restrict(add, 4, 8);
for (var i=0; i<10; ++i)
  fn(i);
sum;  // 4 + 5 + 6 + 7
// → 22
```

<br>
<br>


## References

- [once: Underscore.js documentation](https://underscorejs.org/#once)
- [once: Lodash documentation](https://lodash.com/docs/4.17.15#once)
- [before: Underscore.js documentation](https://underscorejs.org/#before)
- [before: Lodash documentation](https://lodash.com/docs/4.17.15#before)
- [after: Underscore.js documentation](https://underscorejs.org/#after)
- [after: Lodash documentation](https://lodash.com/docs/4.17.15#after)
- [one-time package by Arnout Kazemier](https://www.npmjs.com/package/one-time)
- [onetime package by Sindre Sorhus](https://www.npmjs.com/package/onetime)
- [once package by Isaac Z. Schlueter](https://www.npmjs.com/package/once)


[restrict]: https://github.com/nodef/extra-function/wiki/restrict
[restrictOnce]: https://github.com/nodef/extra-function/wiki/restrictOnce
[restrictBefore]: https://github.com/nodef/extra-function/wiki/restrictBefore
[restrictAfter]: https://github.com/nodef/extra-function/wiki/restrictAfter

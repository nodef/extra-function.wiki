Restrict a function to be used only after a certain number of calls.

> Alternatives: [restrict], [restrictOnce], [restrictBefore], [restrictAfter].

<br>

```javascript
function restrictAfter(x, n)
// x: a function
// n: number of calls after which it is usable
```

<br>

```javascript
const xfunction = require('extra-function');


var count = 0;
var fn = xfunction.restrictAfter(x => ++count, 3);
for (var i=0; i<10; ++i)
  fn(i);
count;
// → 7
```

<br>
<br>


## References

- [after: Underscore.js documentation](https://underscorejs.org/#after)
- [after: Lodash documentation](https://lodash.com/docs/4.17.15#after)


[restrictAfter]: https://github.com/nodef/extra-function/wiki/restrictAfter
[restrict]: https://github.com/nodef/extra-function/wiki/restrict
[restrictOnce]: https://github.com/nodef/extra-function/wiki/restrictOnce
[restrictBefore]: https://github.com/nodef/extra-function/wiki/restrictBefore

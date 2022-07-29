Restrict a function to be used only once.

> Alternatives: [restrict], [restrictOnce], [restrictBefore], [restrictAfter].

<br>

```javascript
function restrictOnce(x)
// x: a function
```

<br>

```javascript
const xfunction = require('extra-function');


var count = 0;
var fn = xfunction.restrictOnce(x => ++count);
for (var i=0; i<10; ++i)
  fn(i);
count;
// → 1
```

<br>
<br>


## References

- [once: Underscore.js documentation](https://underscorejs.org/#once)
- [once: Lodash documentation](https://lodash.com/docs/4.17.15#once)
- [one-time package by Arnout Kazemier](https://www.npmjs.com/package/one-time)
- [onetime package by Sindre Sorhus](https://www.npmjs.com/package/onetime)
- [once package by Isaac Z. Schlueter](https://www.npmjs.com/package/once)


[restrictOnce]: https://github.com/nodef/extra-function/wiki/restrictOnce
[restrict]: https://github.com/nodef/extra-function/wiki/restrict
[restrictBefore]: https://github.com/nodef/extra-function/wiki/restrictBefore
[restrictAfter]: https://github.com/nodef/extra-function/wiki/restrictAfter

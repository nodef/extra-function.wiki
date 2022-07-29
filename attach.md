Attach prefix arguments to leftmost parameters of a function.

> Alternatives: [attach], [attachRight].<br>
> Similar: [bind], [attach].

<br>

```javascript
function attach(x, ...prefix)
// x:      a function
// prefix: prefix arguments
```

<br>

```javascript
const xfunction = require('extra-function');


var fn = xfunction.attach(Math.min, 100);
fn(180, 130);  // Math.min(100, 180, 130)
// → 100

var array = [1];
var fn = xfunction.attach((...vs) => array.push(...vs), 10, 10);
fn(1, 2, 3);  // array.push(10, 10, 1, 2, 3)
array;
// → [1, 10, 10, 1, 2, 3]
```

<br>
<br>


## References

- [partial: Underscore.js documentation](https://underscorejs.org/#partial)
- [partial: Lodash documentation](https://lodash.com/docs/4.17.15#partial)


[attach]: https://github.com/nodef/extra-function/wiki/attach
[attachRight]: https://github.com/nodef/extra-function/wiki/attachRight
[bind]: https://github.com/nodef/extra-function/wiki/bind

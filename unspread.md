Generate a (first) parameter-collapsed version of a function.

> Similar: [spread], [unspread].

<br>

```javascript
function unspread(x)
// x: a function
```

```javascript
const xfunction = require('extra-function');


var fn = xfunction.unspread(Math.min);
fn([7, 4, 9]);  // Math.min(7, 4, 9)
// → 4

var fn = xfunction.unspread((x, i, I) => x.slice(i, I));
fn([[1, 2, 3, 4], 2]);  // [1, 2, 3, 4].slice(2)
// → [3, 4]
```

<br>
<br>


## References

- [Spread syntax (...): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)


[unspread]: https://github.com/nodef/extra-function/wiki/unspread
[spread]: https://github.com/nodef/extra-function/wiki/spread

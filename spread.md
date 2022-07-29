Generate a (first) parameter-spreaded version of a function.

> Similar: [spread], [unspread].

<br>

```javascript
function spread(x)
// x: a function
```

```javascript
const xfunction = require('extra-function');


function sum(x: number[]) {
  var a = 0;
  for (var v of x)
    a += v;
  return a;
}

var fn = xfunction.spread(sum);
fn(1, 2, 3);  // sum([1, 2, 3])
// → 6


var array = [1];

function concat(x: number[]) {
  return array.concat(x);
}

var fn = xfunction.spread(concat);
fn(2, 3, 4);  // concat([2, 3, 4])
// → [1, 2, 3, 4]
```

<br>
<br>


## References

- [Spread syntax (...): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)


[spread]: https://github.com/nodef/extra-function/wiki/spread
[unspread]: https://github.com/nodef/extra-function/wiki/unspread

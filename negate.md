Generate a result-negated version of a function.

<br>

```javascript
function negate(x)
// x: a function
```

```javascript
const xfunction = require('extra-function');


var fn = xfunction.negate(isFinite);
fn(Infinity)
// → true
fn(1)
// → false

var fn = xfunction.negate(isNaN);
fn(1);
// → true
fn(NaN);
// → false
```

<br>
<br>


## References

- [negate: Underscore.js documentation](https://underscorejs.org/#negate)
- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)

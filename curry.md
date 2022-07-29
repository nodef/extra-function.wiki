Generate curried version of a function.

> Alternatives: [curry], [curryRight].

<br>

```javascript
function curry(x, n)
// x: a function
// n: number of parameters [all]
```

```javascript
const xfunction = require('extra-function');


var sub = (x: number, y: number) => x - y;
var fn  = xfunction.curry(sub);
fn(2)(3);  // sub(2, 3)
// → -1

var fn  = xfunction.curry(Math.min, 3);
fn(5)(8)(3);  // Math.min(5, 8, 3)
// → 3
```

<br>
<br>


## References

- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)
- [@spudly/curry package by Stephen Sorensen](https://www.npmjs.com/package/@spudly/curry)
- [chain-function package by Jason Quense](https://www.npmjs.com/package/chain-function)


[curry]: https://github.com/nodef/extra-function/wiki/curry
[curryRight]: https://github.com/nodef/extra-function/wiki/curryRight

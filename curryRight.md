Generate right-curried version of a function.

> Alternatives: [curry], [curryRight].

<br>

```javascript
function curryRight(x, n)
// x: a function
// n: number of parameters [all]
```

```javascript
const xfunction = require('extra-function');


var sub = (x: number, y: number) => x - y;
var fn  = xfunction.curryRight(sub);
fn(2)(3);  // sub(3, 2)
// → 1

var array = [1];
var push2 = (x: number, y: number) => array.push(x, y);
var fn  = xfunction.curryRight(push2, 2);
fn(2)(3);  // push2(3, 2)
array;
// → [1, 3, 2]
```

<br>
<br>


## References

- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)
- [@spudly/curry package by Stephen Sorensen](https://www.npmjs.com/package/@spudly/curry)
- [chain-function package by Jason Quense](https://www.npmjs.com/package/chain-function)


[curryRight]: https://github.com/nodef/extra-function/wiki/curryRight
[curry]: https://github.com/nodef/extra-function/wiki/curry

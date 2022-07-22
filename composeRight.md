Compose functions together, such that result is piped forward.

> Alternatives: [compose], [composeRight].

<br>

```javascript
function composeRight(...xs)
// xs: functions (f, g)
```

```javascript
const {composeRight} = require('extra-function');


var fn = composeRight(Math.abs, Math.sqrt);
fn(-64);  // Math.sqrt(Math.abs(-64))
// → 8

var fn = composeRight(Math.min, Math.sqrt);
fn(22, 9);  // Math.sqrt(Math.min(22, 9))
// → 3
```

<br>
<br>


## References

- [compose: Underscore.js documentation](https://underscorejs.org/#compose)
- [Function composition](https://en.wikipedia.org/wiki/Function_composition)
- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)
- [Haskell composition (.) vs F#'s pipe forward operator (|>)](https://stackoverflow.com/questions/1457140/haskell-composition-vs-fs-pipe-forward-operator)
- [compose-function package by Christoph Hermann](https://www.npmjs.com/package/compose-function)


[composeRight]: https://github.com/nodef/extra-function/wiki/composeRight

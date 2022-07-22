Get the name of a function.

> Similar: [name], [length].

<br>

```javascript
function name(x)
// x: a function
```

```javascript
const {name} = require('extra-function');
const {delay, debounce} = require('extra-function');


name(delay);
// → 'delay'

name(debounce);
// → 'debounce'
```

<br>
<br>


## References

- [Function.prototype.name: MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/name)
- [fn-name package by Sindre Sorhus](https://www.npmjs.com/package/fn-name)


[name]: https://github.com/nodef/extra-function/wiki/name
[length]: https://github.com/nodef/extra-function/wiki/length

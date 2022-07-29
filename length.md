Get the number of parameters of a function.

> Similar: [name], [length].

<br>

```javascript
function length(x)
// x: a function
```

```javascript
const xfunction = require('extra-function');


xfunction.length(() => 0);
// → 0

xfunction.length((x, y) => 0);
// → 2
```

<br>
<br>


## References

- [Function.prototype.length: MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/length)


[name]: https://github.com/nodef/extra-function/wiki/name
[length]: https://github.com/nodef/extra-function/wiki/length

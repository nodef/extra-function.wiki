Invoke a function with specified this-object, and arguments provided individually.

> Similar: [call], [apply].

<br>

```javascript
function call(x, ths, ...args)
// x:    a function
// ths:  this object to invoke with
// args: arguments
```

<br>

```javascript
const xfunction = require('extra-function');


var array = [1];
xfunction.call(Array.prototype.push, array, 2, 3, 4);  // push(2, 3, 4)
array;
// → [1, 2, 3, 4]

var array = [1, 2, 3, 4];
xfunction.call(Array.prototype.splice, array, 1, 2);  // splice(1, 2)
array;
// → [1, 4]
```

<br>
<br>


## References

- [Function.prototype.call(): MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)


[call]: https://github.com/nodef/extra-function/wiki/call
[apply]: https://github.com/nodef/extra-function/wiki/apply

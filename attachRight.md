Attach suffix arguments to rightmost parameters of a function.

> Alternatives: [attach], [attachRight].<br>
> Similar: [bind], [attach].

<br>

```javascript
function attachRight(x, ...suffix)
// x:      a function
// suffix: suffix arguments
```

<br>

```javascript
const {attachRight} = require('extra-function');


var fn = attachRight(Math.min, 100);
fn(180, 130);  // Math.min(180, 130, 100)
// → 100

var array = [1];
var fn = attachRight((...vs) => array.push(...vs), 10, 10);
fn(1, 2, 3);  // array.push(1, 2, 3, 10, 10)
array;
// → [1, 1, 2, 3, 10, 10]
```

<br>
<br>


## References

- [partial: Underscore.js documentation](https://underscorejs.org/#partial)
- [partialRight: Lodash documentation](https://lodash.com/docs/4.17.15#partialRight)


[attachRight]: https://github.com/nodef/extra-function/wiki/attachRight

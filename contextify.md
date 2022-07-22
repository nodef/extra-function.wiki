Contextify a function by accepting the first parameter as this-object.

> Similar: [contextify], [decontextify].

<br>

```javascript
function contextify(x)
// x: a function
```

<br>

```javascript
const {contextify} = require('extra-function');


function count(x, value) {
  var a = 0;
  for (var v of x)
    if (v===value) ++a;
  return a;
}

var fn = contextify(count);

fn.call([6, 3, 4, 3], 3);
// → 2

fn.call([6, 1, 4, 3], 3);
// → 1
```


[contextify]: https://github.com/nodef/extra-function/wiki/contextify

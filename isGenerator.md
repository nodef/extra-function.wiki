Check if value is a generator function.

> Similar: [is], [isAsync], [isGenerator].

<br>

```javascript
function isGenerator(v)
// v: a value
```

```javascript
const xfunction = require('extra-function');


function* naturalNumbers() {
  for (var i=0;; ++i)
    yield i;
}

xfunction.isGenerator(naturalNumbers);
// → true

xfunction.isGenerator(() => 0);
// → false
```

<br>
<br>


## References

- [Check if function is a generator](https://stackoverflow.com/questions/16754956/check-if-function-is-a-generator)
- [is-generator-fn package by Sindre Sorhus](https://www.npmjs.com/package/is-generator-fn)
- [is-generator-function package by Jordan Harband](https://www.npmjs.com/package/is-generator-function)


[isGenerator]: https://github.com/nodef/extra-function/wiki/isGenerator
[is]: https://github.com/nodef/extra-function/wiki/is
[isAsync]: https://github.com/nodef/extra-function/wiki/isAsync

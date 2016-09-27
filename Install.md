## Browser

With separated RulesSet files
```html
<script id="T" src="Thong.js"></script>
<script id="jstag" mime="text/x-Thong-jstag" src="x-Thong-jstag.js"></script>
<script id="tjs" mime="text/x-Thong-tjs" src="x-Thong-tjs.js"></script>
```
Where the `<script>`s' id are used to name the libraries, you can change the global name to avoid conflict with other dependencies.

```javascript

var who = 'world';
const myTpl = "Hello <:who/> !".replace(jstag).T;

console.log( myTpl() );
``` 

## NodeJS

`npm install thong`

```javascript
const T = require('thong');
```
or with es import
```es6
import T from 'thong';
```
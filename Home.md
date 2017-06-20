# Typeof vs instanceof

typeof is string representation of object type.
Recommended use is primitive/simple datatype.

* `typeof 'abc' === 'string'; //true`
* `typeof true === 'boolean'; //true`
* `typeof 99.99 === 'number'; //true`
* `typeof function() {} === 'function'; //true (exception all other complex type would gives u 'object')`
* `typeof undefined === 'undefined'; //true`
* `typeof null === 'object'; //true (exception)`

instanceof compares actual type in prototype chain.
Recommended use are custom/complex datatype.

`var classA = function () {};`   
`var instance = new classA();`   
* `typeof instance; // object`   
* `instance instanceof classA; //true`   
* `instance instanceof Object; //true`   
* `instance instanceof Function; //false :)`   
* `classA instanceof Function; // true`   

# Best way to detect Array, Object, null, undefined values in code (prior to es6)
## Array   
`var arr = [2,3,4];   `
* `arr instanceof Array; //true (however it will also give true for Object. so use smartly. moreover it is not safe in multiple frame scenerio);   `
* `(!!arr.shift) is other good way out.   `
* `Object.prototype.toString.call(arr) === '[object Array]' // true (would work in all scenarios.)   `









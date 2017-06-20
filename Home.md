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
`* typeof instance; // object`   
`* instance instanceof classA; //true`   
`* instance instanceof Object; //true`   
`* instance instanceof Function; //false :)`   
`* classA instanceif Function; // true`   






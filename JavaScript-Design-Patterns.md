## Design Patterns are proven re-usable solutions for software design
### Categories
* Creational - focus on handling object creation mechanisms. e.g. Constructor, prototype, singleton, factory, module revealing

* Structural - helps to ensure that when one part of a system changes, the entire structure of the system doesn't need to do the same. e.g. Decorator, Facade

* Behavioral - focus on improving or streamlining the communication between disparate objects in a system. e.g. Mediator, Observer 

In real world we want our application to be best optimized. Our use case will define the need of pattern type. Nothing is straight forward when it comes to applying design patterns. In this post I will talk about - "Closure vs prototype based patterns", "Module revealing pattern", "Factory", "Singleton", and "Observer". 

**Creating class and objects with Closure Based Patterns**

`var myClass = function (){ `

`var privateVar = 5;`

`this.publicVar = "public";`

`var setter = function (num){`
	`privateVar = num;`
`};`

`var getter = function (){`
	`return privateVar;`
`};`

`return{`
	`setter:setter,`
	`getter:getter`
	`};

`}`

usage

`myObject = new myClass();`

`console.log(myObject.getter());`

**Creating class and objects with prototype based pattern**

`var myClass = function (){`

	`this.publicVar = "public";`

`}`

`myClass.prototype = {`

	`setter:function (num){ publicVar = num; },`
	`getter:function (){ return publicVar; }`

`}`

usage

`myObject = new myClass();`

`console.log(myObject.getter());`

Two important things to notice here
1. In prtotype-based, it is not possible (not easy at least) to create private variables, that is very simple in closure-based one.
2. When it comes to creating static methods (Objects) protoype-based is super easy as anything written in constructor prototype, will be shared by all of its objects and single refrence is passed, which is not easy in closure-based.

**Inheritance with Closure Based Patterns**

`var baseClass = function (name) {`

    `return {`
        `greet: function () {`
            `return name + ' says hi!';`
        `}`
    `};`
	
`};`

`var childClass = function (name, age) {`

	`var age = age;`
	
    `var parent = baseClass(name);`
	
    `return {`
        `greet: parent.greet`
    `}`
	
`};`

Usage

`var shikhar = new baseClass ('shikhar');`

`var chauhan = new childClass ('chauhan', 34);`

`console.log(shikhar.greet()); // shikhar says hi!`

`console.log(chauhan.greet()); // chauhan says hi!`

**Inheritance with Prototype Based Patterns**

`function baseClass(name) {`

    `this.name = name;`
	
`}`

`baseClass.prototype = {`

    `constructor: baseClass,`
	
    `greet: function () {`
        `return this.name + ' says hi!';`
    `}`
`};`

`function childClass(name, age) {`

    `baseClass.call(this, name); // call the super class constructor`
	
    `this.age = age;`
	
`}`

`childClass.prototype = new baseClass(); // inherit the prototype`

`childClass.prototype.constructor = childClass; // set our constructor`

Usage

`var shikhar = new baseClass ('shikhar');`

`var chauhan = new childClass ('chauhan', 34);`

`console.log(shikhar.greet()); // shikhar says hi!`

`console.log(chauhan.greet()); // chauhan says hi!`



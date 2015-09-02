Space also comes with a simple but powerful inheritance system
that can save you from typing `prototype` all the time:

```javascript
var BaseClass = Space.Object.extend({
  Dependencies: { lib: 'OtherCode' },
  sayHello: function() { this.lib.sayHello(); }
});

var MyClass = BaseClass.extend({
  name: '',
  sayHello: function() {
    BaseClass.prototype.sayHello.call(this);
    console.log('I am ' + this.name);
  }
});

var instance = MyClass.create({ name: 'Dominik' });
injector.injectInto(instance);
instance.sayHello(); // logs: 'hello!' and 'I am Dominik'
```

This is also fully compatible with Coffeescript:

```coffeescript
class AwesomeClass extends MyClass
  Dependencies:
    prefixes: 'Prefixes'

  constructor: (properties) ->
    properties.name = "#{@prefixes.random()} #{properties.name}"
    # Calls the Space.Object constructor which
    # assigns all properties to the instance
    super(properties)

prefixes = random: -> 'the amazing' # could return anything
injector.map('Prefixes').to prefixes

instance = AwesomeClass.create({ name: 'Spiderman' });
injector.injectInto instance # provides 'OtherCode' and 'Prefixes'

instance.sayHello() # logs: 'hello!' and 'I am the amazing Spiderman'
```

As nice little sugar on top of "standard" classical inheritance
it also provides an easy way to work with **static** class methods and
properties:

**DEPRICATED:** This is not available anymore in version 2.2.0!

```javascript
var BaseClass = Space.Object.extend(function() { // static constructor

  // "this" is the class (BaseClass) here
  this.getRootClassName = function() {
    return 'BaseClass';
  };

  // Return the class prototype
  return {
    Dependencies: { lib: 'OtherCode' }
    sayHello: function() { this.lib.sayHello() }
  };

});

var MyClass = BaseClass.extend({

  sayHello: function() {
    // You can also access the super class like this
    MyClass.__super__.sayHello.call(this);
    // Static properties and methods are copied to sub-classes
    console.log('My root is ' + MyClass.getRootClassName());
  }
});
```
# C sharp tutorials

**Polymorphism**

1. Method Overriding:

   It's an approach of re implementing the a parent class method under the child class with the same signature.

`class 1`

`{`

 `show()`

 `show(int i)`

 `public virtual void Test()`  // Overridable 

`}`

`Class 2: class 1`

`{`

 `show(string i)`

 `public override void Test()`  // Overriding

 `static void Main()`

`{`

 `Class2 c= new Class2();`

 `c.show();`

 `c.show(10)`

 `c.show("hai");`

 `c.Test();`  // Calling child test method since it is Overriding by child class else it will call parent's Test method

`}`

`}`

Overloading:
1. In this case we define multiple methods with the same name by changing their parameters.
2. This can be performed either within a class as well as between parent and child classes also.
3. While overloading a parent class methods under the child class, child class doesn't require to take any permission from the parent class.
3. Overloading is all about defining multiple behaviors to a method. 

Overriding:
1. In this case we define multiple methods with the same name and same parameters.
2. This can be performed only between parent and child classes but never be performed with the same class.
3. While overriding a parents method under the child class, child class requires permission from it's parent class.
4. Overriding is all about changing the behavior of parent class method under child class.

Note:
1. If we want to override a parents method under child class first that method should be declared by using virtual modifier in parent class.
2. Any virtual method of the parent class can be overridden by the child if required by using override modifier.
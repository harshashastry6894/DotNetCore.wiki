### Fundamentals
* C# is an object oriented programming language developed by Microsoft and it is widely used for developing desktop applications, web applications and web services.
* .NET is a software framework which is designed and developed by Microsoft. The first version of the .Net framework was 1.0 which came in the year 2002.There is a variety of programming languages available on the .Net platform, VB.Net and C# being the most common ones. It is used to build applications for Windows, mobile, web
* **The Common Language Runtime** run-time environment in the .NET Framework that runs the codes and helps in making the development process easier by providing the various services such as memory management, type safety, exception handling, garbage collection, thread management,
* **Garbage Collector** is used to provide the Automatic Memory Management feature. If there was no garbage collector, programmers would have to write the memory management codes which will be a kind of overhead on programmers
* Language specific compiler compiles the source code into the **MSIL(Microsoft Intermediate Language)** which is also know as the **CIL(Common Intermediate Language) or IL(Intermediate Language)**
* **JIT(Just In Time Compiler)** is responsible for converting the CIL(Common Intermediate Language) into machine code or native code using the CLR.
* **FCL(Framework Class Library)** is the collection of reusable, object-oriented class libraries and methods.
* Type safety is provided by the type checker by using the **Common Type System (CTS)** ( value type - int, float, boolean and reference types - objects, strings)
* **namespace** is a collection of classes which is used to group a similar classes together. **assembly** is a collection of namespaces which are compiles to executables or dll's.

### Constructors
* A class is a user defined data type which contains a collection of members, methods, constructors.
* constructors are responsible for initializing of a members of class.
* name of constructor should be the name of class and more over it is a non value returning method.
* every class should have a constructor to create a instance.
* if any constructor is not defined in the class then the compiler will define implicit default constructor (parameter less).
* by default access specifier for constructor is public.

### Types of constructor
1. **default or parameter less constructor** : it will not take any parameters and it can be defined explicitly or it will be defined by implicitly by the compiler.
2. **Parameterized constructors**: It will take parameters and can only defined explicitly by the programmer.
3. **Copy constructor**: used to create a multiple instance for same value. If we have a scenario to create instance for same set of values we can use copy constructor.
ex: https://www.tutorialspoint.com/What-is-a-copy-constructor-in-Chash
4. **Static constructor**: 
     * static constructor is used to initialize the static members 
     * static constructor will not contain any parameters.
     * static constructor will be executed by the compiler and cannot be called by creating instance or explicitly.
     * static constructor can be defined explicitly or compiler will define implicit static constructor by default if there is any static members.
     * static constructor is the first constructor to be called by the program. 
     * static constructor will be called whenever program starts it's execution whereas non static constructor will be called after creating an instance.
     * static constructor will be called only 1 time whereas non static constructor will be call 0 to n times.

### Difference between class variables
* **Variable of a class:** a copy of class that is not initialized 
               
             ex: Student s; (Student type used as a parameter or return type)
* **Instance of a class:** a copy of class that is initialized by using new keyword which has it's own memory and never shared with other instance.
               
             ex: Student s = new Student();
* **Reference of a class:** a copy of class that is initialized by using existing instance and will share the same memory of existing instance

             ex: Student s = new Student(); Student s1 = s;

### Different kind of variables
https://www.geeksforgeeks.org/c-sharp-types-of-variables/

### Encapsulation
Encapsulation, in object oriented programming methodology, prevents access to implementation details.

Abstraction and encapsulation are related features in object oriented programming. Abstraction allows making relevant information visible and encapsulation enables a programmer to implement the desired level of abstraction

**Access specifiers:** used to define the scope of member or methods
* private: methods or members can be accessible only within the class it is defined.
* protected: methods or members can be accessible either within the class or by child class.
* internal: methods or members can be accessible within the specified namespace/project.
* protected internal: methods or members can be accessible within the specified namespace/project or child class of different namespace/project.
* public: methods or members can be accessible by any class in the solution project.

### Polymorphism

**1. Method Overriding:** 
   It's an approach of re implementing the a parent class method under the child class with the same signature.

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

**2. Method Hiding/Shadowing**: is also an approach of re implementing a parent classes method under the child class exactly with the same name and signature.
*  In method overriding child class re implements it's parent class method which are declared as virtual, where as in the method hiding child class can re implement any parent's method even if the method is not declared as virtual.
* We can re implement a parent class method in child class with 2 approaches 

`class 1`

`{`

 `public virtual void Test1() {Cw("parent test1")}`  // Overridable 

 `public virtual void Test2() {Cw("parent test2")}`

`}`

`Class 2: class 1`

`{`

 `public override void Test1() {Cw("child test1")}`  // Overriding

 `public new void Test2() {Cw("child test2")}` // method hiding

`{`

 `Class2 c= new Class2();`

 `c.Test1();` -> child test1 // Calling child test method since it is Overriding by child class else it will call parent's Test method

 `c.Test2();` -> child test2
`}`

`}`

Note: If we don't specifies the new keyword the program will executes but compiler will show warning that it is already declared in parent class.

Difference between overriding and hiding:
A parent class reference even if we created using child class instance can't access any members that are purely defined under the child class but can call overridden members of child class, because overridden members are not considered as pure child class members, but members which are re implemented by using the approach of hiding are considered as pure child class members and not accessible to parent's reference. 

**3. Operator overloading:** 
* Method overloading is an approach of defining multiple behavior's to a method and those behavior's will vary based on the parameters of that method. 
Ex: str = "Hello How are you";
    str.Substring(14);   you
    str.Substring(10);   are you
    str.Substring(10,3); are

* Operator overloading is an approach of defining multiple behavior's to an operator and those behavior will vary based on the operand types between which the operator is used.  
Ex: + can be used as addition operator between integers and concatenation operator between strings.
   [<modifier>] static <return type> operator <opt>(<operand types>)
   {
     Logic
   }
For detailed ex: https://www.youtube.com/watch?v=eBGO0YG9jKs&list=PLVlQHNRLflP-jc5Fbhfdhzv52AWYq836j&index=16

### Abstract classes and methods:

**Abstract method:** A method without any method body is known as abstract method, what the method contains is only declaration of the method. 
**Abstract Class:** A class which contains abstract method is called as abstract class. A class must be abstract if it contains abstract method.

`abstract class Math 

{

public abstract void Add(int x, int y);

}`

* If a method is declared as abstract under any class then the child class of that class is responsible for implementing the method without fail.
* Concept of abstract methods will be nearly similar to the concept of overriding(re implement in child class using override keyword). But abstract method is mandatory to reimplement in child class where as virtual method is optional to re implement in child class.

Abstract class:
* Abstract methods
* Non Abstract methods

Child class of abstract methods:
* Implement each and every abstract method of parent class
* Now only we can consume non abstract methods of parent class
* Abstract method (class) is used when you want to make sure that all the child class should implement that method and name and signature of the method should be same in child class.

Ex: GetArea is a common method in rectangle, circle, traingle. It should be declared as abstract in parent class.

Note: We cannot able to create an instance of abstract class.

### Interface:

Class : it contains only method with method body (non abstract methods)

Abstract class: it can contains both abstract and non abstract methods.

Interface: it contains only abstract methods.

* Every method of interface should be implement by the inherited class.
* Every method of interface is by default abstract so it is not needed to specify abstract keyword explicitly and inherited class is also not required to use override keyword while implementing.
* Multiple inheritance is not supported for class in c# because of ambiguity problem, so in c# we can achieve multiple inheritance through interface. (See part 2 video of interface to get more information)

### Structures:

* Class is a user defined data type.
* Structure is also user defined data type.

* Structures in c language contains only field, but in c# most of the members what class can contain like fields, methods, constructors, properties, operators and methods etc.

syntax: `[access specifier] struct <Name> 
{
body
}`

**Differences:**
* Class is a reference type where structure is value type.
* Memory allocation for class instance is performed on managed heap where as for structure it is performed on stack memory.
* Class is used to represent large volume of data where as structure is used for smaller value of data.

  Eg:  Predefined data type such as object and string are classes where as int, float, double, bool are structures.

* In case of class `new` keyword is mandatory to create an instance where as in structure it is optional.
* Fields of class can be initialized at the time of declaration where as in structure is not possible, either we have initialize in constructor or after instance is created
 
`Test obj;`

` obj.i = 10`.

`struct Test`

`{`

 `int i = 10 // error`

`}`

* In a class we can define any constructor by explicitly and by default implicitly it has parameter less constructor where as in structure we cannot define parameter less constructor explicitly but we can define parameterized constructor explicitly since program will implicitly define parameter less contructor.
* Class supports inheritance where as structure does not support inheritance.

### Enum: Enum is a list of named constant values

### Properties:
* Property is a member of class using which we can expose values associated with a class to the outside environment.
* Property is used to provide get or set or both access to the fields. 
* Property is used over public when the field is restricted either for get or set or set based on some conditions.

### Delegates:
* It is a type safe function pointer
* A delegate holds the reference of a method and then calls the method of the execution
* To call a method using delegate we have 3 steps:
  1. Define a delegate
     [<modifiers>] delegate void|type <Name>(<parameter list>)

     public delegate void AddDelegate(int a, int b);
  2. Instantiating the delegate
     AddDelegate ad = new AddDelegate(p.AddNums);  \\ P is an instance of class program
  3. Call the delegate by passing required parameter values, so that internally the method which is bound with the delegate gets executed.

     ad(100,50); or ad.Invoke(100,50);

### Multicast delegate:
* Is used to hold the reference of more than one method and to invoke all the methods at the same time.
* It is used only when methods having same parameters and return type (Signature).
* Real world example: A Rectangle class is having GetArea and GetPremeiter method with width and height as a parameter. I want to invoke both the methods and get results by passing width and height.
Ex: `public delegate void RectangleDelegate(double width, double height);`

    `RectangleDelegate rd = new RectangleDelegate(p.GetArea);`

    `rd += p.GetPremetier`;

    `rd.Invoke(12.4,24.4);`

Note: when you want to create a multicast delegate make sure that both methods should not return a value (void type), if it is returning a value then last instantiated method result will be overwritten.

### Anonymous methods:
* A method without any name and contains only body and method is defined by the delegate keyword.
* Anonymous method used when method contains small volume or lesser number of lines code so that no need to specify method and return type etc.
Ex: `namespace example`

    `{`
    
    `public delegate string GreetingsDelegate(string name);`

     `class AnonymousEx`

     `{`

      static void Main()

      {

         GreetingsDelegate obj = new delegate (string name);

         {

           return "Hello" + name + " a very good morning!";

         }
 
          string str = obj.Invoke("Scott");

    }

### Generic delegates:
* Pre defined delegates: Func, action, Predicate
* Func: This delegate is used when a method is having return type and it takes up to 16 inputs and 1 output.
* Action: This delegate is used when method return void and it takes up to 16 inputs.
* Predicate: This delegate is used when method return type is Boolean and it takes up to 16 inputs.

### Extension methods:
* extension methods is a mechanism of adding a methods to the existing class or structure (A source code might not be known) without modifying the class.
* inheritance is a mechanism using which we can extend the functionalities of a class, But we cannot inherit the sealed class and also inheritance is not possible for struct.
* If we use inheritance we need to create a instance of child class to call both parent and child class methods.
* Extension methods should be static and class that extends the existing class should be static.
* Extensions methods are defined as static but once they are bound with any class or structure they turn to non static
* If an extension method is defined with same name and signature of existing method of the class and then extension method will not be called since the preference is always goes to original class method.
* First parameter should always type of class which is extending and preceding with this keyword.

Ex: `public static class extension {`

     `public static void test(this Program p) {`
      // code
      `}}`

Example: If we want to add factorial extension method to int or want to add Anagram(palindrome) method to string.

### String vs StringBuilder:
* strings are immutable, you can perform concatenation operation but it will create a new copy.
* StringBuilder is mutable
Ex: StringBuilder sb = new StringBuilder("Hello");
sb.Append("Harsha")

### Exception Handling:
* Exception handling used for runtime errors.
* IndexOutOfBoundsException -> trying to access array elements not in the array range.
* DivideByZeroException
* OverFlowException -> when trying to access more memory than allocated (assigning integer value greater than 64 bit)

### Linq (Language integrated query)
* a query language using which we can write queries on wide variety of data source ( collections, arrays, json, xml, databases)
* introduced in .net framework 3.5
* using c# it is difficult to write complex queries(CRUD) with the introduction of linq we can perform CRUD operation easily as in SQL.
* compile type check and type safe compared to sql
* debugging is possible in linq

syntax: from alias in collection [clauses] select alias | new { columns}
clauses:
where,
group by, order by

In linq we don't have having clause so if we write where after group by then it will act a having clause

**order by :**
* from e in emps orderby e.sal select e
* sal.OrderBy(e => e.sal)
* from e in emps orderby e.sal descending select e
* sal.OrderByDescending(e => e.sal)

**group by :** 
* get number of employees in each department - from e in emps group e by e.dept into G select new { dept = G.key, G.count()}
* sal.GroupBy(e => e.sal)
* get number of employees in each job- from e in emps group e by e.job into G select new { dept = G.key, G.count()}
* sal.GroupBy(e => e.dept)

linq -> https://linqsamples.com/linq-to-objects/aggregation/Min
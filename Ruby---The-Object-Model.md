#  Object and Class
    What's an object? It's just a bunch of instance variables, plus a link to a class. The object's methods don't live in   the object--they live in the object's class, where they are called the instance method of the class.
    What's a class? It's also an object( an instance of Class) and a bunch of instance methods, plus a link to a superclass. Class is a subclass of Module, so class is also a module.

##  Instance variable
Getting the list of instance variable by calling **Object#instance_variables()**


     class Sqllite 
        def sql_method  
            @v =1  
        end  
     end  
     p obj = Sqllite.new  
     p obj.instance_variables  


if do not call the sql_method, the obj can not get the value of the instance variable @v.
## Mehods
We can get a list of an object's methods by calling **Object#methods()**. Most of the object inherit many methods from the **Object**
Use Array#grep() to show the sql_method from obj's method list.
`p obj.methods.grep(/sql/)`


##  Constants
    Any reference that begins with an uppercase letter, including the names of classes and modules, is a constants.
    The scope of constants follows its own special rules, different from the variables, just like in a file system. For Example, you can write **MyModule::MyClass::MyConstant**.

## Classes Revisited
    Classes themselves are nothing but objects
    instance of a class called **Class**
    the methods of a class are the instance methods of Class

    p Class.instance_methods(false)

    p String.superclass
    p Class.superclass
    p Object.superclass
    p Module.superclass
    p BasicObject.superclass

## Open class
## Class definition
# What happened when calling a method
# Object model wrap-up

ASSIGNMENT NO #2:
Q#1:WHAT IS MODIFIER IN JAVA?

Ans: Modifiers are keywords that you add to those definitions to change their meanings. To use a modifier, you its keyword in the definition of a class, method, or variable. ther are to types of modifiers are as follow.
Access control modifier

Non Access Modifier

1) Access control modifier:

A Java access modifier specifies which classes can access a given class and its fields, constructors and methods. Access modifiers can be specified separately for a class, its constructors, fields and methods. Java access modifiers are also sometimes referred to in daily speech as Java access specifiers, but the correct name is Java access modifiers. Classes, fields, constructors and methods can have one of four different Java access modifiers:

private* private Access Modifier

If a method or variable is marked as private (has the private access modifier assigned to it), then only code inside the same class can access the variable, or call the method. Code inside subclasses cannot access the variable or method, nor can code from any external class.

Classes cannot be marked with the private access modifier. Marking a class with the private access modifier would mean that no other class could access it, which means that you could not really use the class at all. Therefore the private access modifier is not allowed for classes.

Example:

public class Clock {

private long time = 0;

}

The member variable time has been marked as private. That means, that the member variable time inside the Clock class cannot be accessed from code outside the Clock class.

* default (package) Access Modifier:

Default access modifier means we do not explicitly declare an access modifier for a class, field, method, etc. A variable or method declared without any access control modifier is available to any other class in the same package. The fields in an interface are implicitly public static final and the methods in an interface are by default public.

* public access modifier

The public access modifier is accessible everywhere. It has the widest scope among all other modifiers.

Example of public access modifier:

package pack;
public class A

{

public void msg()

{

System.out.println("Hello");

}

}

* protected modifiers:

The protected access modifier is accessible within package and outside the package but through inheritance only. The protected access modifier can be applied on the data member, method and constructor. It can't be applied on the class.

Example of protected access modifier:
In this example, we have created the two packages pack and mypack. The A class of pack package is public, so can be accessed from outside the package. But msg method of this package is declared as protected, so it can be accessed from outside the class only through inheritance.

package pack;
public class A {
protected void msg()

{

System.out.println("Hello"); }
}

2)Non Access Modifier

Non-access modifiers do not change the accessibility of variables and methods, but they do provide them special properties. Non-access modifiers are of 5 types:

Final:

     The final modifier for finalizing the implementations of classes, 
      methods, and variables.
Static:

        The static modifier for creating class methods and variables
Abstract:

     The abstract modifier for creating abstract classes and methods.
Synchronized:

The synchronized and volatile modifiers, which are used for threads.

VolatileFinal

Q#2 What is Constructors in Java?

###Ans:Constructors in Java: A constructor is a special method that is used to initialize an object. Every class has a constructor,if we don't explicitly declare a constructor for any java class the compiler builds a default constructor for that class. A constructor does not have any return type.

A constructor has same name as the class in which it resides. Constructor in Java can not be abstract, static, final or synchronized. These modifiers are not allowed for constructor.

Example:
class Car { String name ; String model; Car( ) //Constructor { name =""; model=""; } }

Rules for creating java constructor:

There are basically two rules defined for the constructor.:

Constructor name must be same as its class name
Constructor must have no explicit return type
* There are two types of Constructor:

Default Constructor
Parameterized constructor
1)Default Constructor:

constructor that have no parameter is known as default constructor.

Syntax of default constructor:
(){}

Example of default constructor:
class Bike1 {
Bike1() { System.out.println("Bike is created");

}
public static void main(String args[]) {
Bike1 b=new Bike1();
}

*Explanation:

In the above class,we are not creating any constructor so compiler provides you a default constructor.Here 0 and null values are provided by default constructor.

2)parameterized constructor:

A constructor that have parameters is known as parameterized constructor. Parameterized constructor is used to provide different values to the distinct objects.

Example:
class Student4 {

int id;

String name;

Student4(int i,String n) {
id = i;
name = n;
}
void display(){System.out.println(id+" "+name); }
public static void main(String args[]){
Student4 s1 = new Student4(111,"Karan");
Student4 s2 = new Student4(222,"Aryan");
s1.display();
s2.display();
}
}
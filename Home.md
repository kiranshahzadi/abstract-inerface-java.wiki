## what is Abstract?

Java Abstract classes are used to declare common characteristics of subclasses. An abstract class cannot be instantiated. It can only be used as a superclass for other classes that extend the abstract class. Abstract classes are declared with the abstract keyword. Abstract classes are used to provide a template or design for concrete subclasses down the inheritance tree.

A class must be declared abstract when it has one or more abstract methods. A method is declared abstract when it has a method heading, but no body – which means that an abstract method has no implementation code inside curly braces like normal methods do.

### Example of a shape class as an abstract class:-

abstract class Shape {

	public String color;
	
        public Shape() {
	}
	public void setColor(String c) {
		color = c;
	}
	
         public String getColor() {
		
         return color;
	}
	
        abstract public double area();
}


## What is an interface?

Interface looks like class but it is not a class. An interface can have methods and variables just like the class but the methods declared in interface are by default abstract (only method signature, no body). Also, the variables declared in an interface are public, static & final by default. 


### Declaration of interface:-

Interfaces are declared by specifying a keyword “interface”.

interface MyInterface
{
  
   public void method1();
  
   public void method2();
}


### Interface Implementation:-

Class implements interface but an interface extends another interface.

interface MyInterface

{
   public void method1();
   
   public void method2();

}

class XYZ implements MyInterface

{
  
  public void method1()
 
 {
     
 System.out.println("implementation of method1");
 
 }
 
 public void method2()
 
 {
     
     System.out.println("implementation of method2");
 
 }
  
    public static void main(String arg[])
 
 {
     
      MyInterface obj = new XYZ();
      
     obj. method1();
 
 }

}
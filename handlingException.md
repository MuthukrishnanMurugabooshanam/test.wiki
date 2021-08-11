Welcome to the test wiki!
# Exception Handling 

The exception handling in java is one of the powerful mechanism to handle the runtime errors so that normal flow of the application can be maintained. Exception Handling is a mechanism to handle runtime errors such as ClassNotFound, IO, SQL, Remote etc.

In java, exception is an event that disrupts the normal flow of the program. It is an object which is thrown at runtime.
Types of Exception

There are mainly two types of exceptions: checked and unchecked where error is considered as unchecked exception. The sun microsystem says there are three types of exceptions:
1.Checked Exception
2.Unchecked Exception
3.Error

Difference between checked and unchecked exceptions
## 1) Checked Exception
The classes that extend Throwable class except RuntimeException and Error are known as checked exceptions e.g.IOException, SQLException etc. Checked exceptions are occured at compile-time.
## 2) Unchecked Exception
The classes that extend RuntimeException are known as unchecked exceptions e.g. ArithmeticException, NullPointerException, ArrayIndexOutOfBoundsException etc. Unchecked exceptions are not occured at compile-time rather they are checked at runtime.
## 3) Error
Error is irrecoverable e.g. OutOfMemoryError, VirtualMachineError, AssertionError etc.

Java Exception Handling Keywords

There are 5 keywords used in java exception handling.

1.try
2.catch
3.finally
4.throw
5.throws
Java Multi catch block
If you have to perform different tasks at the occurrence of different Exceptions, use java multi catch block.
Let's see a simple example of java multi-catch block.
1.public class TestMultipleCatchBlock{  
2.  public static void main(String args[]){  
3.   try{  
4.    int a[]=new int[5];  
5.    a[5]=30/0;  
6.   }  
7.   catch(ArithmeticException e){System.out.println("task1 is completed");}  
8.   catch(ArrayIndexOutOfBoundsException e){System.out.println("task 2 completed");}  
9.   catch(Exception e){System.out.println("common task completed");}  
10.  
11.   System.out.println("rest of the code...");  
12. }  
13.}  

Rule: At a time only one Exception is occured and at a time only one catch block is executed.
Rule: All catch blocks must be ordered from most specific to most general i.e. catch for ArithmeticException must come before catch for Exception . (otherwise compile time error)

Java finally block
Java finally block is a block that is used to execute important code such as closing connection, stream etc.
Java finally block is always executed whether exception is handled or not.
Java finally block must be followed by try or catch block.
Note: If you don't handle exception, before terminating the program, JVM executes finally block(if any).

Rule: For each try block there can be zero or more catch blocks, but only one finally block.
Note: The finally block will not be executed if program exits(either by calling System.exit() or by causing a fatal error that causes the process to abort).

Java throw keyword
The Java throw keyword is used to explicitly throw an exception.
We can throw either checked or uncheked exception in java by throw keyword. The throw keyword is mainly used to throw custom exception. We will see custom exceptions later.
The syntax of java throw keyword is given below.
throw exception;  

1.public class TestThrow1{  
2.   static void validate(int age){  
3.     if(age<18)  
4.      throw new ArithmeticException("not valid");  
5.     else  
6.      System.out.println("welcome to vote");  
7.   }  
8.   public static void main(String args[]){  
9.      validate(13);  
10.      System.out.println("rest of the code...");  
11.  }  
12.}  
Test it Now
Exception in thread main java.lang.ArithmeticException:not valid


Java Exception propagation
An exception is first thrown from the top of the stack and if it is not caught, it drops down the call stack to the previous method,If not caught there, the exception again drops down to the previous method, and so on until they are caught or until they reach the very bottom of the call stack.This is called exception propagation.
Rule: By default Unchecked Exceptions are forwarded in calling chain (propagated).
Program of Exception Propagation
1.class TestExceptionPropagation1{  
2.  void m(){  
3.    int data=50/0;  
4.  }  
5.  void n(){  
6.    m();  
7.  }  
8.  void p(){  
9.   try{  
10.    n();  
11.   }catch(Exception e){System.out.println("exception handled");}  
12.  }  
13.  public static void main(String args[]){  
14.   TestExceptionPropagation1 obj=new TestExceptionPropagation1();  
15.   obj.p();  
16.   System.out.println("normal flow...");  
17.  }  
18.}  
Output:exception handled
       normal flow...

In the above example exception occurs in m() method where it is not handled,so it is propagated to previous n() method where it is not handled, again it is propagated to p() method where exception is handled.
Exception can be handled in any method in call stack either in main() method,p() method,n() method or m() method.

Rule: By default, Checked Exceptions are not forwarded in calling chain (propagated).
Program which describes that checked exceptions are not propagated
1.class TestExceptionPropagation2{  
2.  void m(){  
3.    throw new java.io.IOException("device error");//checked exception  
4.  }  
5.  void n(){  
6.    m();  
7.  }  
8.  void p(){  
9.   try{  
10.    n();  
11.   }catch(Exception e){System.out.println("exception handeled");}  
12.  }  
13.  public static void main(String args[]){  
14.   TestExceptionPropagation2 obj=new TestExceptionPropagation2();  
15.   obj.p();  
16.   System.out.println("normal flow");  
17.  }  
18.}  
Output:Compile Time Error

Java throws keyword
The Java throws keyword is used to declare an exception. It gives an information to the programmer that there may occur an exception so it is better for the programmer to provide the exception handling code so that normal flow can be maintained.
Which exception should be declared
Ans) checked exception only, because:
unchecked Exception: under your control so correct your code.
error: beyond your control e.g. you are unable to do anything if there occurs VirtualMachineError or StackOverflowError.
Advantage of Java throws keyword
Now Checked Exception can be propagated (forwarded in call stack).
It provides information to the caller of the method about the exception.
Java throws example
Let's see the example of java throws clause which describes that checked exceptions can be propagated by throws keyword.
1.import java.io.IOException;  
2.class Testthrows1{  
3.  void m()throws IOException{  
4.    throw new IOException("device error");//checked exception  
5.  }  
6.  void n()throws IOException{  
7.    m();  
8.  }  
9.  void p(){  
10.   try{  
11.    n();  
12.   }catch(Exception e){System.out.println("exception handled");}  
13.  }  
14.  public static void main(String args[]){  
15.   Testthrows1 obj=new Testthrows1();  
16.   obj.p();  
17.   System.out.println("normal flow...");  
18.  }  
19.}  
Test it Now
Output:
exception handled
normal flow...

Rule: If you are calling a method that declares an exception, you must either caught or declare the exception.
There are two cases:
1.Case1:You caught the exception i.e. handle the exception using try/catch.
2.Case2:You declare the exception i.e. specifying throws with the method.

Java Custom Exception
If you are creating your own Exception that is known as custom exception or user-defined exception. Java custom exceptions are used to customize the exception according to user need.
By the help of custom exception, you can have your own exception and message.
Let's see a simple example of java custom exception.
1.class InvalidAgeException extends Exception{  
2. InvalidAgeException(String s){  
3.  super(s);  
4. }  
5.}  
1.class TestCustomException1{  
2.  
3.   static void validate(int age)throws InvalidAgeException{  
4.     if(age<18)  
5.      throw new InvalidAgeException("not valid");  
6.     else  
7.      System.out.println("welcome to vote");  
8.   }  
9.     
10.   public static void main(String args[]){  
11.      try{  
12.      validate(13);  
13.      }catch(Exception m){System.out.println("Exception occured: "+m);}  
14.  
15.      System.out.println("rest of the code...");  
16.  }  
17.}  
Test it Now
Output:Exception occured: InvalidAgeException:not valid
       rest of the code...

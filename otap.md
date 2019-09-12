  class Program
    {
        static void Main(string[] args)
        {

            int[] arrayheight = { 10, 9, 10, 9, 8, 7, 10, 8, 8, 7 };
            bool[] arraybool = new bool[10];
            int i = 0;
            arraybool = Program.bestpath(arrayheight);



        }
        public bool[] bestpath(int[] array)
        {
            while (i < 9)
            {
                if (arrayheight[i] >= arrayheight[i + 1])
                {
                    arraybool[i] = true;
                    i++;
                }
                else
                {
                    arraybool[i] = false;
                    i++;
                }



            }
            foreach (bool value in arraybool)
            {
                Console.WriteLine(value);

            }
        }
    }



## Question
## What is the best way to rethrow a previously caught exception? Give an example.


When an exception is caught, we can perform some operations, like logging the error, and then re-throw the exception. Re-throwing an exception means calling the throw statement without an exception object, inside a catch block. It can only be used inside a catch block.

https://algorithms.tutorialhorizon.com/graph-print-all-paths-between-source-and-destination/

Recursive algorithm to find possible paths between  2 given nodes


https://www.pluralsight.com/guides/throw-re-throw-expectations
https://berserkerdotnet.github.io/blog/rethrow-exception-correctly-in-dotnet/

The easiest way to rethrow the exception without losing the original stack trace is to just do throw and don’t pass the exception object. Here is the same DoSomeUsefulWork method that just does throw:

https://www.geeksforgeeks.org/find-paths-given-source-destination/
namespace CSharpException
{
    public class Program
    {
        public static void Main(string[] args)
        {
            try
            {
                DoSomeUsefulWork();
            }
            catch(Exception ex) { Console.WriteLine(ex.StackTrace); }
        }

        private static void DoSomeUsefulWork()
        {
            try
            {
                ICanThrowException();
                ICanThrowException();
            }
            catch (Exception ex)
            {
                Log(ex);
                throw ex;
            }
        }

        private static void ICanThrowException()
        {
            throw new Exception("Bad thing happened");
        }

        private static void Log(Exception ex)
        {
            // Intentionally left blank
        }
    }
}
========================================================



int ringHights= [10, 9, 10, 9, 8, 6, 10, 8, 8, 6];

pattern = [];

var startHeight = 10;
var currPos = startHeight;
var result = [];
for(i = 1; i < ringHeights.length; i++ ) {
	// pass 1: 10 >= 9
	// pass 2: 9 >= 10
	// pass 3: 10 >= 9
	if( currPos >= ringHeights[i]) {
		result.push(true);
	} else {
		result.push(false);
	}
	currPos = ringHeights[i];
	true, false

}

// To find all possibilties
for(var position= 1; position< ringHeights.length; position++) {
	findPossibilities(position) 
}

findPossibilities(position) {
	for(i = position; i < ringHeights.length; i++ ) {

	}
}


move() {

}

Run 1:

Run 2:
Run 3:
Run 4:
Run 5:
Run 6:



 

## 2 of 4
##  
## Question
## What is the output when this program is run? Explain what is happening.
public class Something
{
abstract class Animal {
public abstract void sayHello();
}
class Cow : Animal {
public override void sayHello()
{
Console.WriteLine("moo!");
}
}
class Dog : Animal {
public override void sayHello()
{
Console.WriteLine("woof!");
}
}
class Cat : Animal {
public override void sayHello()
{
Console.WriteLine("meow!");
}
}
void sayHello(Animal a)
{
Console.WriteLine("??!");
}
void sayHello(Dog d)
{
Console.WriteLine("woof!");
}
public static void main(String[] args)
{
new Something().doIt();
}
public void doIt()
{
Animal[] animals = {new Cow(),new Dog(),new Cat()};
foreach (Animal animal in animals) {
animal.sayHello();
sayHello(animal);
}
}
}

## Output:

Main Function calls doIt() method by Creating instance of Something class
DoIt method creates instance of Animals array and calls 3 classes in the following order
1.Cow
2.Dog
3.Cat

animal.sayHello();=> As Cow,Dog and Cat classes inherited by Animal class. this sayHello method of respective classes will be called during its turn.
Follwed by sayHello() method of Animal class

//Calls Cow class followed by its say hello method
1. moo!
2. ??!
// Calls Dog followed by its say hello method
3.woof!
4.??!
// Calls cat followed by its say hello method
5.meow!
6.??!

## Question
## What is the best way to re
## throw a previously caught exception? Give an example.


 Re-throwing an exception means calling the throw statement without an exception object, inside a catch block. It can only be used inside a catch block.
 
We have a Calculator class with Divide method. In .NET, when a number is being divided by 0, it throws the DivideByZeroException. In the Divide method, we have code to catch this exception, log to the console, and re-throw the exception.

When we pass  0 as a divisor, it prints as "Can't divide by 0" to the console before re-throwing the exception.
Stack trace maintains proper information, pointing to line 26 as the line that the error occurred at, even though it was re-thrown on line 32.

**If we call throw keyword with exception object , stack trace shows information like, error occured in the line where exception thrown  rather than the line it occured.**
**So, its always best practive to use 'throw' keyword while rethrowing an exception **


using System;

namespace MyApp
{
    class Program
    {
        static void Main(string[] args)
        {
            var calculator = new Calculator();

            Console.WriteLine("Enter number");
            int number = int.Parse(Console.ReadLine());

            Console.WriteLine("Enter divisor");
            int divisor = int.Parse(Console.ReadLine());

            Console.WriteLine(calculator.Divide(number, divisor));
        }

        class Calculator
        {
            public int Divide(int number, int divisor)
            {
                try
                {
                    return number / divisor;
                }
                catch (DivideByZeroException)
                {
                    //TODO: log error
                    Console.WriteLine("Can't divide by 0");
                    throw;//propage this error
                }

            }
        }
    }
}



## Any one of the best paths represented as a boolean array eg. 10 ->10 -> 9 -> 8 ->8 -> 8 -> 6(passes
## through 7 rings) would be represented as-
## {true, false, true, true, true, false, false, true, true, true}

int[] ringHeights={10,9,10,9,8,6,10,8,8,6};
int firstposition =10
bool[] bestpath(int[] ringHeights)
{
for(i = 0; i < ringHeights.length; i++ )
{
if(bool[i-1]==false)
{
ringheight[i]=ringheight[i-1]
}
if(ringheight[i] >= ringheight[i+1])
{
bool[i] = true
}
else
{
bool[i] = false
}
}
}
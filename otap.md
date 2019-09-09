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



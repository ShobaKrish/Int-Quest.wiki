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
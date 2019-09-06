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
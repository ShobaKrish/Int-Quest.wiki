1.SQL query to identify duplicate rows:

select  ID ,count(id) from tabl group by id having count(id) > 1


2.Use of generic in real world
**Using int** 
class ListOperation  
    {  
        public static int Addition()  
        {  
            List<int> list = new List<int>();  
            list.Add(5);  
            list.Add(9);  
            int result = 0;  
            foreach (int value in list)  
            {  
                result += value;  
            }  
            return result;  
        }  
    }  

**using object**
class Program
{
    static void Main(string[] args)
    {
        List<Address> addressList = new List<Address>();

        addressList.Add(new Address() { 
            Street = "Main Street",
            Zip = "1234"
        });
    }
}

public class Address
{
    public string Street { get; set; }

    public string Zip { get; set; }
}

3.Class diagram to create - ex survey onkey

4.bodmas rule

5. [123,132,45,678,92]=> [1231324567892]
list of non negative integer into single
value = value.Replace(",","");


**using string.join**
**convert int array to string array and replace comma with empty space**
int[] array = {1,2,3,4,5};

string ids = String.Join(",", array.Select(p=>p.ToString()).ToArray());

//output  = "1,2,3,4,5";

5.anagram- check whether the given string is a anagram 
ex:tac,act


Logic

The following is the logic.

Convert both strings to character arrays.
Sort the character arrays in ascending/descending order, but use the same ordering on both of the character sets.
Create two strings out of the two sorted character set arrays.
Compare the strings.
If they are not equal, they are not Anagrams.



class Program  
    {  
        static void Main(string[] args)  
        {  
           //Receive Words from User  
            Console.Write("Enter first word:");  
            string word1 = Console.ReadLine();  
            Console.Write("Enter second word:");  
            string word2 = Console.ReadLine();  
   
            //Add optional validation of input words if needed.  
            //.....  
   
            //step 1  
            char[] char1 = word1.ToLower().ToCharArray();  
            char[] char2 = word2.ToLower().ToCharArray();  
   
            //Step 2  
            Array.Sort(char1);  
            Array.Sort(char2);  
   
            //Step 3  
            string NewWord1 = new string(char1);  
            string NewWord2 = new string(char2);  
   
            //Step 4  
            //ToLower allows to compare the words in same case, in this case, lower case.  
            //ToUpper will also do exact same thing in this context  
            if (NewWord1 == NewWord2)  
            {  
                Console.WriteLine("Yes! Words \"{0}\" and \"{1}\" are Anagrams", word1, word2);  
            }  
            else  
            {  
                Console.WriteLine("No! Words \"{0}\" and \"{1}\" are not Anagrams", word1, word2);  
            }  
   
            //Hold Console screen alive to view the results.  
            Console.ReadLine();  
        }  
    }

https://www.geeksforgeeks.org/given-an-array-of-numbers-arrange-the-numbers-to-form-the-biggest-number/


**6. Using Recursive CTE **

Creating a Recursive Common Table Expression –
A recursive CTE is one that references itself within that CTE. The recursive CTE is useful when working with hierarchical data as the CTE continues to execute until the query returns the entire hierarchy.

A typical example of hierarchical data is a table that includes a list of employees. For every employee, the table provides a reference to that person’s manager. That reference is itself an employee ID within the same table. You can use a recursive CTE to display the hierarchy of employee data.

If a CTE is created incorrectly it can enter an infinite loop. To prevent this, the MAXRECURSION hint can be added in the OPTION clause of the primary SELECT, INSERT, UPDATE, DELETE, or MERGE statement.

A table is created:

CREATE TABLE Employees
(
  EmployeeID int NOT NULL PRIMARY KEY,
  FirstName varchar(50) NOT NULL,
  LastName varchar(50) NOT NULL,
  ManagerID int NULL
)

INSERT INTO Employees VALUES (1, 'Ken', 'Thompson', NULL)
INSERT INTO Employees VALUES (2, 'Terri', 'Ryan', 1)
INSERT INTO Employees VALUES (3, 'Robert', 'Durello', 1)
INSERT INTO Employees VALUES (4, 'Rob', 'Bailey', 2)
INSERT INTO Employees VALUES (5, 'Kent', 'Erickson', 2)
INSERT INTO Employees VALUES (6, 'Bill', 'Goldberg', 3)
INSERT INTO Employees VALUES (7, 'Ryan', 'Miller', 3)
INSERT INTO Employees VALUES (8, 'Dane', 'Mark', 5)
INSERT INTO Employees VALUES (9, 'Charles', 'Matthew', 6)
INSERT INTO Employees VALUES (10, 'Michael', 'Jhonson', 6) 
After the Employees table is created, following SELECT statement, which is preceded by a WITH clause that includes a CTE named cteReports is created:

WITH
  cteReports (EmpID, FirstName, LastName, MgrID, EmpLevel)
  AS
  (
    SELECT EmployeeID, FirstName, LastName, ManagerID, 1
    FROM Employees
    WHERE ManagerID IS NULL
    UNION ALL
    SELECT e.EmployeeID, e.FirstName, e.LastName, e.ManagerID, 
      r.EmpLevel + 1
    FROM Employees e
      INNER JOIN cteReports r
        ON e.ManagerID = r.EmpID
  )
SELECT
  FirstName + ' ' + LastName AS FullName, 
  EmpLevel,
  (SELECT FirstName + ' ' + LastName FROM Employees 
    WHERE EmployeeID = cteReports.MgrID) AS Manager
FROM cteReports 
ORDER BY EmpLevel, MgrID 



**Identify the continuous alphabets?**
Example ABAcus





1.Data structure 
2.Reference type and value types example
3.Stack memory  and heap memory
4.Reverse a string without using Reverse() and for loop
5.Max limit store in List  and How u  manage memory in storing list
6.Anugular : What is component. How do u run angular code , unit test ,debug
7.Diff between Httpget and HTTP post
8. Datastructure conceptin c# 
9.Diff between Array,Array List ,List Item
10.How to reverse a string without Array.reverse / for loop 
Ans: Linq
https://www.c-sharpcorner.com/blogs/reverse-string-without-inbuilt-function-and-using-inbuilt-function
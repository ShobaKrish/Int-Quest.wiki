SP :
It is a pre-compiled object that compiles for the first time and the compiled object is saved,
which executes whenever it is called 
We can modify he input parameter
It is optional(it can return a value or may not return a value)
SP cn have both input and output parameter
Sp allows Select statement as well as the insert/update/delete statement
We cannot use SP in where/having clause
Exceptions can be handles in sp using try catch block
We can use transactions in procedures

Function : 
It compiles and executes every time whenevr it is called

We cannot modify the input parameter
It must return a value
It can have only input parametre
Functions can be called from procedures

Functions allows only select statement
We can use Functions in where/having clause
Try- catch block cannot be used in a function
We cannot use transactions in functions



Interface: 

A class can inherit multiple interfaces
It cannot have Fields 
It cannot have access modifiers, by default it is public
IT can have only declaration,not implementation .
It has only abstract methods
Speed is comparatively slow

Abstraction:
A class can inherit only one abstract class
It can have fields
It can have access specifiers
It can have implementation
It has both abstract and non -abstract menthods
Abstractclass is fast



try – A try block is used to encapsulate a region of code. If any code throws an exception within that try block, the exception will be handled by the corresponding catch.
catch – When an exception occurs, the Catch block of code is executed. This is where you are able to handle the exception, log it, or ignore it.
finally – The finally block allows you to execute certain code if an exception is thrown or not. For example, disposing of an object that must be disposed of.
throw – The throw keyword is used to actually create a new exception that is the bubbled up to a try catch finally block.



 directive: 

The directives are instructions that specify optional settings in Asp.Net, but they are not rendered as part of the HTML page return to the client browser. These instructions include registering a custom control, page language etc

Page Directive:

to registrer the page language

Eg:
<%@ Page Language="C#" AutoEventWireup="true"  CodeFile="Default.aspx.cs" Inherits="_Default" %>

AutoEventWireup controlled the automatic binding of page events based on the method naming convention. 
The default is true, which performs the automatic lookup and binding. 
If it is set to False then you should create methods with any name and bind them to page events explicitly



Caching :
storing frquent;y used data/information in  memory

Types: 
 
Output Caching : Output cache stores a copy of the finally rendered HTML pages or part of pages sent to the client.

Page caching : To cache a entire page output
Eg:
<%@ OutputCache Duration = 5 VaryByParam = "ID" %>


Fragment caching:
segment of a page cached

Eg: contact us page in main page 

Data caching :
Data is cached in the form of object

Cache["Website"] = "CSharpCorner";  





Generic and collections:

Collections

//List of students
ArrayList studentList = new ArrayList();
Student objStudent = new Student();
objStudent.Name = "Rajat";
objStudent.RollNo = 1;
 
studentList.Add(objStudent);
 

Any datatype can be added in the arraylist.


List<Student> lstStudents = new List<Student>();
 
Student objStudent = new Student();
objStudent.Name = "Rajat";
objStudent.RollNo = 1;
 
lstStudents.Add(objStudent);

Datatype specified in the list can only be added to a list(lststudent)





Answer



1. Can we have multiple constructor?
yes. Using Constructor overloading

2. Row Lock in sql?
ROWLOCK means that SQL will lock only the affected row, and not the entire table or the page in the table where the data is stored when performing the delete.

3.UPDLock()
 you should use UPDLOCK when you read a value that you plan to 
update later in the same transaction to prevent the value from changing.

4. Types of exceptions?
1. SystemException Eg:Nullreference Exception ,Index Out of Range 
2. ApplicationException 
SystemException class is used for CLR related runtime errors.
Exception class includes important properties e.g Message, StackTrack, InnerException, data etc

Attribute Routing


What is Attribute Routing
Using the [Route] attribute to define routes is called Attribute Routing

How to enable Attribute Routing
In ASP.NET Web API 2, Attribute Routing is enabled by default. The following line of code in WebApiConfig.cs file enables Attribute Routing.

config.MapHttpAttributeRoutes()

Example:
public static class WebApiConfig
{
    public static void Register(HttpConfiguration config)
    {
        // Attribute routing.
        config.MapHttpAttributeRoutes();

        // Convention-based routing.
        config.Routes.MapHttpRoute(
            name: "DefaultApi",
            routeTemplate: "api/{controller}/{id}",
            defaults: new { id = RouteParameter.Optional }
        );
    }
}

Include [Route] attribute abpve the method in controller

Example:

public class BooksController : ApiController
{
    [Route("api/books")]
    public IEnumerable<Book> GetBooks() { ... }

    [Route("api/books/{id:int}")]
    public Book GetBook(int id) { ... }

    [Route("api/books")]
    [HttpPost]
    public HttpResponseMessage CreateBook(Book book) { ... }
}


Using Route Prefix:
You can set a common prefix for an entire controller by using the [RoutePrefix] attribute:

[RoutePrefix("api/books")]
public class BooksController : ApiController
{
    // GET api/books
    [Route("")]
    public IEnumerable<Book> Get() { ... }

    // GET api/books/5
    [Route("{id:int}")]
    public Book Get(int id) { ... }

    // POST api/books
    [Route("")]
    public HttpResponseMessage Post(Book book) { ... }
}


Can we use both Attribute Routing and Convention-based routing in a single Web API project
Yes, both the routing mechanisms can be combined in a single Web API project. The controller action methods that have the [Route] attribute uses Attribute Routing, and 

the others without [Route] attribute uses Convention-based routing.

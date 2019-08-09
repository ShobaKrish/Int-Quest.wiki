1.what is character array? difference between char array and array 
2.convert string to char array and vice versa
3.copy class object to list and vice versa



TCS on 22 Sep 2018

1.diff between function and sp
2.can we have multiple constructors
3.try catch finally ?
4.rowlock in sql 
5.inbuilt function in db ex:getdate()
6.differet types of executions 
7.Do function overloading have same retur type or different datatype
8.error logs in catch 
9.web config (wat are the items included in this file)
10.How u maintaining Data archival process ?
11.diff between dataset and datatble
13.diff between execute scalar and execute non query()
14.diff between ang 2 and ang 4
15.explain abstraction ,encapsulation ,inheritance with example
16.multiple inheritance or interface expalin
17.table variables in  sql and can it be passed as parameter in stored procedure
18.can constructor can have a different name or it should be same as its   method name
19.about deadlock in sql

** Answers**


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

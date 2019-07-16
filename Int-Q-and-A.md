




Question 1 :
Given the following data in a table called EML_TB:
COMPANY_ID CUSTOMER_ID STATUS 1 3453453 SENT
1 3488453 ERROR 1 3453453 SENDING 2 4453453 SENT 3 3489453 SENT
2 1345453 ERROR 3 3487453 SENT 3 3453453 SENT 3 3454553 SENT



select * from Customer
drop table Customer
 select 1 as COMPANY_ID  , 3453453 as CUSTOMER_ID ,'SENT' as STATUS into Customer
 select 1 as COMPANY_ID  , 3453453 as CUSTOMER_ID ,'SENDING' as STATUS into Customer

 insert into customer
  
 select 1 ,3488453 ,'ERROR'
 select 1 ,3453453 ,'SENT'
select 2 ,4453453 ,'SENT'
select 3 ,3489453 , 'SENT'
select 2 ,1345453 ,'ERROR'
select 3 ,3487453 , 'SENT'
select 3 ,3453453 , 'SENT'
select 3 ,3454553 ,'SENT'


solution:
COMPANY_ID SENDING SENT ERROR 1 1 1 1 2 0 1 1 3 0 4 0


Script:

select   * from EML_TB
select * from 
(
select company_ID,status,customer_ID from EML_TB
) as tbl
pivot(
count(customer_ID) for status in(Sending,Sent,Error)
) as pvt
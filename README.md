SQL INJECTION :
     SQL injection is a Security Vulnerability that occurs when attacker is able to manipulate a web application
     data base queries by inserting malicious SQL code into user input fields.
     The injection queries can manipulate the underlying database to retrieve ,modify or delete sensitive data.
     Example:
     The injections like select * from name where name_id =1234 or 1=1
     l=l is always true.
     
  The commands should be used for sql injection :

SQL : structured query language
Select : To retrieve the data from database or to select something
Insert :Insert the values into database
Update : to modify the data or to update the existing values
Delete : delete the value
Union : To combine the tables
Order by : causes used for sorting the columns
schema : schematic (structure of database)
'  : sql value/commands which we can check with the database
?  : Query

Types of sql injection :

1 .In-band SQL Injection
    → The most common and straightforward.
    →Attacker uses the same channel (web page) to inject and receive results.
   Examples:
   Error-based SQLi → attacker forces errors to get DB info.
   Union-based SQLi → attacker uses UNION SELECT to fetch hidden data.

2. Blind SQL Injection
      →Application doesn’t show errors or results directly.
      →Attacker infers results by sending queries that return true/false responses.
Two main forms:
Boolean-based blind:
Example:
id=1 AND 1=1   → returns normal page
id=1 AND 1=2   → returns blank/different page
Time-based blind:
Example:
id=1; IF(1=1, SLEEP(5), 0)
If page delays, attacker knows the condition was true.

3. Out-of-band SQL Injection
   → Data is retrieved using a different channel (e.g., DNS or HTTP requests).
   →Useful when normal output is blocked but DB can still send data out.

Example in MySQL:
SELECT load_file('/etc/passwd');




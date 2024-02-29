### Cloud Security Principles and Frameworks

* Why this topic matters as it relates to what you are studying in this module.

This was a very important topic to learn because in almost all of the companies would all use SQL in their infrastructure. This is very versatile topic. 

1. **What is SQL injection?**

In SQL injection attacks, attackers exploit vulnerabilities in the application's input mechanisms to insert malicious SQL code into the queries that are executed against the database.  

2. **Can you give an example of how a hacker could use SQL injection to gain unauthorized access?**

 A hacker notices this and decides to trick the website into letting them in without the correct credentials. They do this by typing special characters into the username and password fields, which messes up the website's instructions to the database. Instead of logging in properly, the hacker's input tricks the website into thinking they're a valid user, granting them access to the website's sensitive information or even control over the whole system.

3. **What are some ways to prevent SQL injection attacks on a web server?**

To prevent SQL injection attacks on a web server, use techniques like parameterized queries or prepared statements to keep user input separate from SQL commands, validate and sanitize input to ensure it matches expected formats, limit database permissions to the minimum necessary, escape user input when constructing SQL queries dynamically, enforce strict access controls within the application, and regularly audit code for vulnerabilities while conducting security testing to identify and fix weaknesses before attackers can exploit them.

## Work Cited

Buckbee, M. (2022, February 25). Understanding SQL Injection, Identification and Prevention. Www.varonis.com. https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1

## Things I want to know more about
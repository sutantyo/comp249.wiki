** WORK IN PROGRESS **


**Notes on security**

Covered topics:
* Target:
    * server and transport layer security (web server, db, communication channel)
    * application layer security
* Attacker motivation
    * gain access, store things, run things, steal things, break things, show off
    * use your server as stepping stone to other target (or part of botnet)
* Port scanning
* Buffer overflow (bleh!)
* Cracking password
    * password file
* Denial of Service:
    * crash the server using buffer overflow
    * flood network using botnet
* Protecting against server attacks
* Protecting against transport layer attacks
* Pineapple (no, not ペンパイナッポーアッポーペン)

Resources:

http://exploringjs.com/



Checkpoint:


Javascript quirks:

Types

We declare Javascript variables using the keyword `var`, which can hold various types. There are no data types in Javascript, like in Java, so whatever variable you declare can hold various types, and most annoyingly, can CHANGE types. It can be super confusing. 

You can use `typeof()` function to check the type of a variable or values. For example:
```
> typeof(1)
< "number"
> typeof("a")
< "string"
> typeof('a')
< "string"
> typeof(a)
< "object"
> a = 'a'; typeof(a)
< "string"
```
If you start performing operations


Hoisting

Adding object property at runtime

In languages like 
**checkpoint: show me at least one XSS vulnerability**

Chrome has built-in XSS protection, so one of the vulnerability won't work (by the way, I saw two, but there could be more). It seems to work fine on Firefox though. You can disable Chrome's XSS protection by adding the option `--disable-xss-auditor` (add this to the shortcut). 

## Notes on security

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

### Learning more about (basic) web security

If you want to learn a bit more about web security, and this is rather advanced (i.e. not 249!), I recommend the following website: 

https://pentesterlab.com/exercises/web_for_pentester/course. 

(there is also part two: https://pentesterlab.com/exercises/web_for_pentester_II)

You need to set up a virtual machine using virtualbox, which is not something trivial for a 2nd year computing student, but if you are really keen, you can ask me about it. 

## JavaScript

Resources (maybe too advanced for 249):

* http://exploringjs.com/
* https://github.com/getify/You-Dont-Know-JS

Steve has covered [DOM structure](https://www.youtube.com/watch?v=z7_fM-CwCtY) (first part of practical) and [JavaScript application structure](https://www.youtube.com/watch?v=R5PTBa9dNbc)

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
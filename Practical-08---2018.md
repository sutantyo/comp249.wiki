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
* Pineapple (no, not [ペンパイナッポーアッポーペン](https://www.youtube.com/watch?v=0E00Zuayv9Q))


### Learning more about (basic) web security

If you want to learn a bit more about web security, and this is rather advanced (i.e. not 249!), I recommend the following website: 

https://pentesterlab.com/exercises/web_for_pentester/course. 

[there is also part two:](https://pentesterlab.com/exercises/web_for_pentester_II)

You need to set up a virtual machine using virtualbox, which is not something trivial for a 2nd year computing student, but if you are really keen, you can ask me about it. 

## JavaScript

Resources (maybe too advanced for 249):

* http://exploringjs.com/
* https://github.com/getify/You-Dont-Know-JS

Steve has covered [DOM structure](https://www.youtube.com/watch?v=z7_fM-CwCtY) (first part of practical) and [JavaScript application structure](https://www.youtube.com/watch?v=R5PTBa9dNbc). The main takeaway from the second video is how to write an anonymous function:
```
{function() {
   /* insert function body here */
})()
```
Using this construct, you won't be polluting the scope (will demonstrate in class).

## Javascript quirks

I personally think that it is very useful to outline some of JavaScript quirks when contrasted with other languages, because there are a few things which are so different compared to other languages (Java and Python in particular). 

### Implicit type conversion

We declare Javascript variables using the keyword `var`, which can hold various types. There are no data types in Javascript, like in Java, so whatever variable you declare can hold various types, and most annoyingly, can CHANGE types. It can be super confusing. 

These are not examinable as far as I know (I don't think you will be asked to code in the exam), but hopefully you won't get too frustrated when you encounter them later on. 

Here are the main sources:

* https://developer.telerik.com/featured/seven-javascript-quirks-i-wish-id-known-about/
* http://2ality.com/2013/04/12quirks.html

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
Now, what happens if you start combining types? Try the following:
```
> typeof('a'+1)
> typeof('a'-2)
> typeof(1+2)
> typeof({a:1,b:2})
> typeof({a:1,b:2}+1)
```
Moral of the story, apart from remembering that string+number=string? Not much. However, you could do a mistake such as grabbing an input from the html thinking that it's a number, but it's actually a string, and then performing mathematical operation on it.

### Hoisting

What output do you think this code will produce:
```
var x = 10;

function f(){
  console.log(x);
  var x = 5;
  console.log(x);
}
```
Want to see something crazier? I'm not sure if this is still called hoisting, but to me it's super similar:
```
function f(){
  var t = 5;
}
f()
t
```
You will get x is undefined. Sounds right to me. 

Now do this
```
function f(){
  t = 5;
}
f()
t
```
You will get t = 123. Try it. I once wrote a code with this mistake, and it took me days to find this bug.

### No value

JavaScript has `undefined`, `null`, `NaN` and ``, and these all evaluates to not having a value, e.g. for the if statement
```
if (!x)
  console.log("x has no value")
```
if you assign x to one of the above values, then it will print out the statement. However, this works for `false`, `0`, annnnnddddd `-0`!!!


### Triple equality

You may be used to equality using `==` (and `!=`) in just about every other language, but JavaScript also has `===` (and `!==`), which in my opinion, you should use. `===` works as `==` does in other languages, whereas `==` is slightly different because it induces type coercion (in layman terms, it converts one of the variables so that both are the same type).

Therefore, you will see things like
```
1 == '1'
0 == false (I guess this is in c as well)
'' == false
'' == 0
'   123 ' = 123
```

### Modifying object property

In Java, if you have an object A, with properties x and y, then you access them using A.x and A.y. 
If you try to access A.z, you will get some sort of error. 

Not so in JavaScript. It will add that property to the object for you, even during run time. 

### Parameter passing

JavaScript doesn't really care if you call a function without supplying all the parameters, or if you give it too many parameters.
```
function f(a,b){ return a+b }
f(1,2)
3
f(1,2,3,4)
3
f(1)
NaN
f()
NaN
```
More details here: http://2ality.com/2013/05/quirk-parameters.html

### More scope troubles

I don't have time to write this up yet, but you can read it here: http://2ality.com/2013/05/quirk-closures.html

### The value of `this`

You will probably see this (no pun intended) in the future. We'll talk about it when we get there.
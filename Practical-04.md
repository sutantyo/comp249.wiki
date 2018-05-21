**checkpoint: implement forms to compute BMI**

You should be able to show me a working webserver by now and so you need to add a route that can handle form processing. Read more about forms below.

## URLs and HTTP

**Question 1**

The anatomy of a URL request:

1. the scheme (e.g. http or https)
2. the host (www.example.com)
3. the path (www.example.com/this/is/a/path)
4. the query string (www.example.com/example.php?a=5&b=3)
5. the fragment identifier (www.example.com/index.html#hello)

By now you should also have the ability to capture all of the above information using your Bottle routes. We have done (3) in Week 2, and this week you should be able to implement (4) with your forms. I recommend that you practice this just to make sure that you can do it.

**Question 2**

Can you spot the three different URLs? If the host information is missing, which host would you be using?

**Question 3**

To see the GET headers, you can use Live HTTP headers extension (google it for Firefox or Chrome). If you want to stay sane, I recommend closing all other tabs (especially YouTube or Facebook) and set Settings to accept only Document. Formatted option is nice as well. 

I think these are the most important sequence of actions when your browser accesses the URL:

1. You type in the URL 
2. Browser does a DNS look up
3. Browser sends HTTP request to the web server
4. Server handles the request 
5. Server sends back a response
6. Browser renders the HTML
7. Browser sends request for extra objects in the HTML

You can google around for a more complete reference. Here is what I used: http://igoro.com/archive/what-really-happens-when-you-navigate-to-a-url/

## Python 

In case you are still unclear about the following code:

```
if __name__ == "__main__":
    print("The output of your program is: ")
```

It is actually quite simple, if you have a script with `if __name__ == "__main__"`, then whatever is under the conditional will be run only when you run the script directly, and NOT when it is imported by another script.

I will demonstrate in class if you like. 

## Form processing

Main reference: http://pwp.stevecassidy.net/bottle/forms-processing.html

Make sure you understand the difference between GET and POST. The main difference is where the form data is located, and how you access it using the route. Give both versions a try on your webserver.

## Python and SQLite

The final task is quite a big jump, but I since ISYS114 is a pre-requisite for this subject, at least you have seen databases before. 
I am under the impression that you do not need to do much SQL in 249, so at least for now you should be good with just the following keywords:

- SELECT
- WHERE
- ORDER BY
- INSERT
- UPDATE
- DELETE
- ... and maybe some built-in functions (AVG, MAX, MIN, COUNT)

Readings: 

- http://pwp.stevecassidy.net/python/pysqlite.html (in particular read the last section titled Adding Parameters to Queries).
- http://pwp.stevecassidy.net/bottle/bottle-sqlite.html
- More thorough reference: https://docs.python.org/2/library/sqlite3.html

**Note** if you are using the ? template to insert just one value into the SQL string, you still need to put it inside a tuple, and the way to do this is to write `(item, )` (don't forget that comma). 

Maybe the hardest concept is what a **cursor** is. It basically is your interface to talk to the SQL server. The closest thing I can imagine is if you think of a set of rows as a Java ArrayList, and then your cursor is simply an iterator. Anyway, you don't really need to understand why it works. Just understand how it works.

The functions in the database.py have one input parameter; the connection to the database. Notice that to connect to the database, we use
```
import sqlite3

db = sqlite3.connect('database.name')
```
and the `db` object is what we pass to individual functions.

Then in each function, the structure is the same:

1. Write an sql statement:
```
sql = "INSERT INTO table_name VALUES(?,?)"
```
2. Create a cursor:
```
cursor = db.cursor()
```
3. Execute the script (note that value1 and value2 will be substituted into the two ? placeholder above)
```
cursor.execute(sql,(value1,value2)) 
```
or for multiple statements:
```
cursor.executescript(sql)
```
4. Commit the database
```
db.commit()
```




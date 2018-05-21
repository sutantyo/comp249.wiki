The task today involves web scraping and writing python scripts to do a GET/POST request. The checkpoint for this week is to write a POST request to crack the password. 

## Web Scraping

Main reference: http://pwp.stevecassidy.net/data/crawling.html
Beautiful soup reference: https://gist.github.com/yoki/b7f2fcef64c893e307c4c59303ead19a

## GET/POST request script

Main reference: http://pwp.stevecassidy.net/data/scripting-forms.html#sending-a-post-request

The main code you need to write is:
```
data = urlencode({ #insert your parameters here})
fd = opener.open(url,data.encode('utf-8'))
response = fd.read()
fd.close()
```
It might be safer to use the with statement:
```
with opener.open(url, data.encode('utf-8')) as fd:
  response = fd.read()
```

You might want to read the part on 'Blocking Automated Scripts' since it seems like something Steve might ask in the exam. 


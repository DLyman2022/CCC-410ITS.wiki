### Tool Scenario(s)
> The plan is to give at least 2 scenarios to test per tool (Lynis withstanding)
1) Wfuzz
> All general documentation, for specific questions on how to use certain options and arguments and so on, can be found at [Github_Documentation](https://github.com/xmendez/wfuzz) or [Other Documentation](https://wfuzz.readthedocs.io/en/latest/).

> Test Scenario 1: **Checking Subdomains (http://www.(website).(.com/.edu/etc)/(some_subdomain)** 
  - WFUZZ is a brute forcer, which means it will use the wordlists available to us to find if a certain subdomain exists if we specify the keyword _FUZZ_ in the http://www.website.com/FUZZ location, we can see if (based on the payload) that we get a response from the server.
* Below is the syntax used + the outcome (in a file)
> Syntax: 
```
wfuzz -c -f /home/kali/ok_cgi_vulnweb.txt,raw -w /usr/share/wordlists/wfuzz/vulns/cgis.txt --sc 200 http://testphp.vulnweb.com/FUZZ
```
  
* Output/Outcome: [Outcome for vulnweb](https://github.com/DLyman2022/CCC-410ITS/blob/main/ok_cgi_vulnweb.txt)

> Test Scenario 2: **Checking Username and Passwords**
- This was run against http://baidu.com with outcome(s)/output, with the syntax as well.
> Syntax: 
```
wfuzz -c -f /home/kali/ok_baidu-sql.txt,raw -w /usr/share/wordlists/wfuzz/Injections/SQL.txt --sc 200 -d 'username=admin&password=FUZZ' http://baidu.com
```
  - **-f** writes out to the file located /home/(user)/ok_baidu-sql.txt,raw (raw specifying how it is printed out-- json would print it in a json format, html in html, so on)
 - **--sc** will show code for specific characters/words/lines, such as the response code we would hope to find (**200**)
- **-d** uses post data (such as above) to, and **-w** is used to specify wordlists (such as above)
* Output/Outcome: [Outcome for baidu.com](https://github.com/DLyman2022/CCC-410ITS/blob/main/ok_baidu-sql.txt)

2) FFUF
> Test Scenario 1:
* Syntax: 
```

```
Output (in file form):

> Test Scenario 2:
* Syntax:
```

```

Output (in file form):

3) Dirsearch


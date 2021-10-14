### Tool Scenario(s)
> The plan is to give at least 2 scenarios to test per tool (Lynis withstanding)
1) Wfuzz
> All general documentation, for specific questions on how to use certain options and arguments and so on, can be found at [Github_Documentation](https://github.com/xmendez/wfuzz) or [Other Documentation](https://wfuzz.readthedocs.io/en/latest/).

> Test Scenario 1: **Checking For Directory Names (http://www.(website).(.com/.edu/etc)/(some_subdomain)** 
  - WFUZZ is a brute forcer, which means it will use the wordlists available to us to find if a certain subdomain exists if we specify the keyword _FUZZ_ in the http://www.website.com/FUZZ location, we can see if (based on the payload) that we get a response from the server. Even responses like 400 (Bad Request), 403 (Forbidden) and 301/302 (Moved Permanently/Found Redirect) and 503 (Service Unavailable) are better than no response at all.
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
- ffuf (or Fuzz Faster U Fool), like Wfuzz, works to use the FUZZ keyword to brute force particular parts of a URL. While it can generally be used to fuzz GET and POST data, it has great properties when it comes to finding hidden files, directories, and/or subdomains. ffuf is also a bit more recent and is written in the 'go' language, which processes things faster (in my experience) than Wfuzz.
> Test Scenario 1: **CHECKING SUBDIRECTORIES FOR YAHOO WITHOUT DNS**
* Syntax: 
```
ffuf -c -w ~/Desktop/SecLists/Discovery/DNS/subdomains-top1million-5000.txt  -mc 200 -u http://yahoo.com -H "HOST: FUZZ.yahoo.com" -of md  -o /home/kali/yahoo-subdom2.txt
```
- Like Wfuzz, -c and -w act the same, but **-mc** matches the codes (status codes like 200, 404, 400, 302, etc). 
- **-u still defines the URL while **-H** denotes a header (HOST: FUZZ.yahoo.com for example)
- **-of** sets the file format and **-o /dir/to/file/somethingsomething.txt** writes the output file-- instead of copying all information, only the matches results go here (much easier to read).

Output (in file form):
[Output for FUZZ.yahoo.com](https://github.com/DLyman2022/CCC-410ITS/blob/main/yahoo-subdom2.txt)

(In the interest of time, I will only have one test until I have more time to work with FFUF)
> Test Scenario 2:
* Syntax:
```

```

Output (in file form):

3) Dirsearch


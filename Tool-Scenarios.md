### Tool Scenario(s)
> The plan is to give at least 2 scenarios to test per tool (Lynis withstanding)
1) Wfuzz
> All general documentation, for specific questions on how to use certain options and arguments and so on, can be found at [Documentation](https://github.com/xmendez/wfuzz) or [Other Documentation](https://wfuzz.readthedocs.io/en/latest/).

> Test Scenario 1a: **Checking Subdomains (http://www.(website).(.com/.edu/etc)/(some_subdomain)** 
  - WFUZZ is a brute forcer, which means it will use the wordlists available to us to find if a certain subdomain exists if we specify the keyword _FUZZ_ in the http://www.website.com/FUZZ location, we can see if (based on the payload) that we get a response from the server.
* Below is the syntax used + the outcome (in a file)

> Test Scenario 2a: **Checking Username and Passwords**

> Test Scenario 2b: **
2) FFUF

3) Dirsearch


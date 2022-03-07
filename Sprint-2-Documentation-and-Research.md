As far as things go, this page is dedicated to write-ups and documentation of work done/tasks completed during the current sprint. 

### Writeups of tasks completed/tasks in-the-works 
During this period, a fair amount got done, and despite a couple of unturned stones (tasks), I would say it was pretty productive. 

1) Kickoff Meetings -

2) Progress Reports/Reflections -

3) Configuration/Exporting - Everything more or less remains the same, but as things get changed more often, please look at [[System Inventory]] and [[System Configuration]]. To export a template, you can either refer to 

4) Keeping an eye on vCenter - After noticing at least one or two instances in which the server/network had crashed/gone down. This is less a task and more a constant reminder to check the server to maximize uptime... but it still has to completed, otherwise the system downtime could range from hours to weeks if left unchecked! While the latter is an exaggeration, it is a realistic expectation for anything left unchecked. If we leave anything unchecked for long enough, the likelihood that it remains offline could be as long as it takes for a user (or users) to bring it back up. Typically, it can be as quick as 20 to 30 minutes, or as slow as a complete hour.

5) Searching vulnerabilities - Using NIST and a select keyword (web application), I was able to look at some of the results from the [search results ](https://nvd.nist.gov/vuln/search/results?form_type=Basic&results_type=overview&query=web+application&search_type=all&isCpeNameSearch=false) listed here. Penetration testing, after all, is defined as a simulated attack that is authorized against a computer system or network. Unlike a vulnerability scan or assessment, this focuses more on exploiting the weaknesses rather than just looking for them. Thankfully, since I have remote access to my virtual machines, it becomes easier to test this than just relying on a local connection. I am unsure exactly which vulnerabilities may be worth testing at the time of writing this (as there are a little over 4000 listed), _however_, I might be able to use https://web.archive.org/ to do a bit of passive recon while looking at any points that might be of interest that can be exploited without actually touching any target systems could be (and typically is) increasingly useful. It is possible that, depending on what I would like to show, I could use a combination of tools for the reconnaissance portion, but it will vary depending on whether the recon being done is active or passive. An example was ran below on :

### Documentation/Research

https://archive.org/web/ 
## Tools
* Less descriptive list can be found [here](https://github.com/DLyman2022/CCC-410ITS/issues/3)

***

1) WFuzz ([located here](https://github.com/xmendez/wfuzz))
* Despite appearing as nothing more web content scanner, it can be used in a variety of ways. The way we want to use it, of course, is more for the Web Application Pentesting application. Generally, it will be used to find and exploit web application vulnerabilities for the service. It provides value for security assessments (for web applications), and the documentation for this tool can be found at this [link](https://wfuzz.readthedocs.io/en/latest/), with the latest release being available [here](https://github.com/xmendez/wfuzz/releases/tag/v3.1.0).

2) Although, I could use a slightly more updated version called ([ffuf](https://github.com/ffuf/ffuf))
* This tool in particular is capable of Virtual Host Discovery, while also being able to 'fuzz' (finding implementation bugs with malformed/semi-malformed data injection, as per [OWASP](https://owasp.org/www-community/Fuzzing)) either POST data/a GET Parameter, alongside many other possiblities listed in the github.

3) Dirsearch (Although this is more of a web path scanner, to an extent I could use dirbuster, too)
[Dirsearch can be found here](https://github.com/maurosoria/dirsearch).
* This would be more for brute forcing directories/files in webserves, so I don't know if it qualifies as much as it could for this particular capstone, but it will require at least Python 3.7 or higher. I think this could be useful in particular situations, but perhaps it may unsuitable for this project. Would likely be one of at least two systems for reconnaissance. 

4) Lynis [Found here](https://tools.kali.org/vulnerability-analysis/lynis)
* This could be used more to harden the system depending on the system we are working with-- it could help patch holes where there are holes so that the system can be hardened. While likely an unnecessary tool for this project, I think it can provide value for defense on the system once we are actually on that system. This may be an afterthought, but a good tool to use to help harden the system if needs be. 

5) Shodan -- More for vulnerability scanning than anything. 
   - [For CLI](https://cli.shodan.io/)
   - [Shodan Website](https://www.shodan.io/)
* Honestly, this is more for recon to see vulnerabilities, so it more-or-less acts as a vulnerability scanner, although it may be completely unnecessary overall, or at least in the early stages of this project. Other services could be used, but this is what I have to work with at this point.
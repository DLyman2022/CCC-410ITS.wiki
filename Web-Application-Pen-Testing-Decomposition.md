## Mindmap
**In no way is this the final product-- this will be updated. These aren't even the final tool(s)/technique(s)-- the list would be too large to actually fit in one mindmap-- it's likely more tools will be added very soon.
![image](https://user-images.githubusercontent.com/54783242/133005452-1637ad94-0404-4b5a-a6b7-00179b5bf8af.png)

This was made using Mindmap and can be found at [Web Application Pen Testing](https://atlas.mindmup.com/2021/09/b952a110141d11ecb1b8c1383d15a553/_web_application_pen_testing/index.html) on mindmap. 

### Outline
* Web Application Pen-Testing
	* Tools/Techniques

		This list is purely tenative, and there is no way to determine exactly what will be on here and what will make the final list at this point in time-- I feel the true list may be too big for this mindmap, and it may need further honing.
		* Vulnerability Scanner(s)
			* Nmap

				This isn't necessarily hard to use, but it might be hard to use it in the most effective way possible (pointing back to SEC335), as any number of options can be used.
				* Check Vulnerabilities/See Weaknesses

					This is a grey area for a reason-- the vulnerabilities/weakness in the system could be excruciatingly simple using a certain technique (or something like that) or it could be extremely difficult to leverage. Since there hasn't been much implemented yet, there isn't much to go on at this point in time.
					* Implement Technique/Tool
			* Nessus

				Would take a bit to set up-- but the upsides are worth it, as knowing what vulnerabilities I would be working with is the most essential part of this entire project.
		* Password Cracker(s)

			This entire section relies, to a greater extent, on if something like rsmangler/cewl ends up being used. Whether this becomes a focal point or not is up for debate at this point in time.
			* Hydra
			* John the Ripper
			* Medusa
			* ncrack
		* Passive Recon (?)

			These tools are meant to make as little contact as possible with the system while gathering an abundance of information that I could use in combination with my technique(s)/tool(s).
			* Nslookup
			* Others
				* Netcraft
				* ExifTool
			* theHarvester
		* Miscellaneous (?)
			* cewl (Custom Wordlist Generator)

				If there are things to be found, no matter what they are (they could be anything), it would be useful to make a wordlist if I need to start brute-forcing for any passwords or information.
			* rsmangler

				If necessary, this will help expand the possibilities of the password that I woul
			* metasploit

				This will take a bit of time, as it may become an integral (but not overwhelming) part of the project to have-- it won't be the focal point, but it will definitely help if used. Plenty of payloads and vulnerabilities to work with to gain varying levels of access.
			* BeEF
			* PHP
		* Active Recon
	* Research
	* Infrastructure

		For the system to work, I am unsure exactly how complex the system needs to be, but I daresay that it might be useful to figure out if I would be using something along the lines of VMWare or VCenter, and exactly how vast the network needs to be.  This is just the groundwork for what it should look like, at least at this point in time.
		* Virtual Machines
			* Windows (10)
			* Linux
				* Kali
				* CentOS (7)
			* VCenter
		* Firewall(s)
			* Vyos

				Could take a bit to set up (networking, configuring, making sure any rules that need to get set up do get setup... nothing substantial, but an unnetworked system is a messy system, and connectivity between machines is presumably horrid)
		* Networking/Configuration
		* Victim Network/Vulnerable Machines
			* Deploy Machines
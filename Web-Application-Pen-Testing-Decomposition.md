## Mindmap
**In no way is this the final product-- this will be updated. These aren't even the final tool(s)/technique(s)-- the list would be too large to actually fit in one mindmap-- it's likely more tools will be added very soon.
![image](https://user-images.githubusercontent.com/54783242/133005452-1637ad94-0404-4b5a-a6b7-00179b5bf8af.png)

This was made using Mindmap and can be found at [Web Application Pen Testing](https://atlas.mindmup.com/2021/09/b952a110141d11ecb1b8c1383d15a553/_web_application_pen_testing/index.html) on mindmap. 

### Outline (Notes)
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

				This is increasingly reliant on the fact that if password cracking is a complete/required necessity-- if I have to use rsmangler and CEWL, then it's increasingly likely that I will have to use any of the password cracking tools that I have at my disposal.
			* John the Ripper

				This would take a bit longer since there are more steps, but it would be able to go through things quite effectively-- it's not a game-breaker but it will require a bit more work. The previous referral to how this works will be SEC335.
			* Medusa 
                                Refer to Hydra-- same logic applies
				
			* ncrack
                                Refer to Hydra-- same logic applies
				
		* Passive Recon (?)

			These tools are meant to make as little contact as possible with the system while gathering an abundance of information that I could use in combination with my technique(s)/tool(s).
			* Nslookup
			* Others
				* Netcraft

					
				* ExifTool

					Recommended (if not required) to use Metagoofil in correspondence with one another. This, again, relies on a domain or website to actually be useful, and I can't say for sure that this tool is necessary at this point in time. My last encounter with this tool was a bit troubling, so I find this one slightly more difficult.
			* theHarvester

				There are plenty of ways in which passive recon can work here, but this will definitely help in the most basic sense. This tool may not be entirely useful, but I assume it can be used to provide at least meager recon (although a company probably won't be my target here, so it may not be useful because a website/company is not the main focus).
		* Miscellaneous (?)
			* cewl (Custom Wordlist Generator)

				If there are things to be found, no matter what they are (they could be anything), it would be useful to make a wordlist if I need to start brute-forcing for any passwords or information.
			* rsmangler

				If necessary, this will help expand the possibilities of the passwords that I would use to eventually crack.
			* metasploit

				This will take a bit of time, as it may become an integral (but not overwhelming) part of the project to have-- it won't be the focal point, but it will definitely help if used. Plenty of payloads and vulnerabilities to work with to gain varying levels of access.
			* BeEF

				Not incredibly hard to set up, but will indeed take time to do so correctly. Definitely could be implemented for a webhook to use against other machines, especially any victim machines. (Yet... could be a lot more complex, as well!)
			* PHP

				This would use a PHP shell, which would require that I at least set up some form of HTTP Webpage first before developing a PHP Script that can be either really simple (like making a web shell) or really complex (like making more complex web shells with more functionality)
		* Active Recon
	* Research
	* Infrastructure

		For the system to work, I am unsure exactly how complex the system needs to be, but I daresay that it might be useful to figure out if I would be using something along the lines of VMWare or VCenter, and exactly how vast the network needs to be.  This is just the groundwork for what it should look like, at least at this point in time.
		* Virtual Machines

			The systems themselves aren't necessarily hard to set up-- although they might require a bit of work if doing so from scratch. VCenter would make things easier but nothing is exactly set in stone. For this reason alone, I cannot give descriptions for all of the nodes, but the ones that count.
			* Windows (10)
			* Linux
				* Kali

					Would likely use at the exploitation box (to exploit, not to be exploited, as it may appear) on the Windows and/or CENTOS Box.
				* CentOS (7)
			* VCenter

				Hub for machines (Although, this could be changed to VMWare if needs be, which would add a bit more complexity, but nothing too crazy)
		* Firewall(s)
			* Vyos

				Could take a bit to set up (networking, configuring, making sure any rules that need to get set up do get setup... nothing substantial, but an unnetworked system is a messy system, and connectivity between machines is presumably horrid)
		* Networking/Configuration

			This is extremely crucial, but for the most part easy-- it's just going to take some time because it may take a bit to map which IPs are going where and why, and what rules need to be setup to maintain a connection amongst all (Active) machines
		* Victim Network/Vulnerable Machines
			* Deploy Machines
<img src="https://github.com/Be-Secure/Be-Secure/blob/master/bes_theme/assets/images/favicon.png" width="250" height="150"> </img>
### Be-Secure - An innovative way for OSS security
***

Its an umbrella of open source security projects, utilities tracker and maintained by the Be-Secure community.
Developers can easily learn secure development practices and are proactively guided by Be-Secure security environments to apply those practices and automatically informed when action is needed to prevent, remediate, or mitigate security issues. 

Developers, auditors, and regulators can create new Be-Secure security environments and easily distribute security policies that are enforced through tooling and automation, providing continuous assurance of the results. Security assessment environments aid developers and researchers to identify security issues, like unintentional vulnerabilities and have this information swiftly flow - backward through the supply chain to someone who can rapidly address the issue. <p> Be-Secure Community members can provide information and notifications about product defects, mitigations, quality, and supportability and have this information rapidly flow forward across the ecosystem system to all users, and users can rapidly update their software or implement mitigations as appropriate.


### A broad approach for solving OSS security puzzle 
***


There are mainly 5 stages with which Be-Secure ensure OSS security.


<img src="https://github.com/jobyko/Be-Secure-blog/blob/main/assets/img/5-stage.PNG" width="800" height="250">

With these step an open source software security is being ensured. Based on the tool/application the approach will change drastically even thought the steps remains the same. 

### Steps in Details 


## Setting up an environment integrated with tool.
***

### How a tool become a BeSman environment

Normally for tool requires a set of supplementary objects to work in a fine way which will include,
* Configuration files.
* Auxiliary utilities, 
* Pre-defined files apart from configuration files etc. 
			
Most of the time either lack any additional file or erroneous configuration files the tool installation becomes tedious task. Apart from the difficulty in installation this can also cause lose of huge amount of time. 

		
BeSman environment concept is the efficient solution to address this situation. It is environment which will be accessible by the bes tool which is a open source tool developed by Be-Secure community. This environment will wrap all the requried files, utilities  and the end user only needs to bring up the environment with bes command. 
		
Technically a BeSman environment is a vm instance with active tool. For setting up a BeSman environment user requires
		
1. Oracle virtual box
2. Vagrant (which is a HashiCorp OSS)
		
Advantage of this BeSman environment approach include, <br>
Environment make the installation fast and easy process. Only with one or two command user will able to get the application running. 
	
## Scan application with various open source tools with aim of getting CVE
***

Vulnerability

A cybersecurity vulnerability is any weakness within an organization’s information systems, internal controls, or system processes that can be exploited
		 
Even though the technologies are improving, the number of vulnerabilities are also increasing. 	
		
### Type and name of common scanning tool and its features
There are different type of scanning  tools both OSS and commercial software which will expose the vulnerabilities,  some among the list includes, 
* Snyk
* ZAP

> Currently used tool inside the Be-Secure is ZAP tool. 
<p> Proposed tools include, 
			
1. CodeQL
2. GitLab security 
3. Sonatype lift 
4. WhiteSource lift
   


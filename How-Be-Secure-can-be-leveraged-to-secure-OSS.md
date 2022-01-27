### Be Secure An innovative way for OSS security
      Its an umbrella of open source security projects, utilities tracker and maintained by the Be-Secure community.


### A broad approach for solving OSS security puzzle 

There are mainly 5 stages with which Be-Secure ensure OSS security.


<img src="https://github.com/jobyko/Be-Secure-blog/blob/main/assets/img/5-stage.PNG" width="800" height="250">

With these step an open source software security is being ensured. Based on the tool/application the approach will change drastically even thought the steps remains the same. 

### Steps in Details 


## Setting up an environment integrated with tool.
### [How a tool become a BeSman environment]

Normally for tool requires a set of supplementary objects to work in a fine way which will include,
* Configuration files.
* Auxiliary utilities, 
* Pre-defined files apart from configuration files etc. 
			
	> Most of the time either lack any additional file or erroneous configuration files the tool installation becomes tedious task. Apart from the difficulty in installation this can also cause lose of huge amount of time. 

		
BeSman environment concept is the efficient solution to address this situation. It is environment which will be accessible by the bes tool which is a open source tool developed by Be-Secure community. This environment will wrap all the requried files, utilities  and the end user only needs to bring up the environment with bes command. 
		
Technically a BeSman environment is a vm instance with active tool. For setting up a BeSman environment user requires
		
1. Oracle virtual box
2. Vagrant (which is a HashiCorp OSS)
		
			
### [What are the advantage of converting the tool to  a BeSman environment.]

Environment make the installation fast and easy process. Only with one or two command user will able to get the application running. 
	
## Scan application with various open source tools with aim of getting CVE
### [What is a vulnerability]

A cybersecurity vulnerability is any weakness within an organization’s information systems, internal controls, or system processes that can be exploited
		 
Even though the technologies are improving, the number of vulnerabilities are also increasing. 	
		
### [Type and name of common scanning tool and its features]
there are different type of scanning  tools both OSS and commercial software which will expose the vulnerabilities some among the list includes, 
* Snyk
			
### [Currently used tool in be-secure]
> Currently used tool inside the Be-Secure is ZAP  tool. 
Proposed tools include, 
			
1. CodeQL
2. GitLab security 
3. Sonatype lift 
4. WhiteSource lift

### [Snyk - an introduction.]
   
   
## Exploit the application based on the vulnerabilities
### [What is exploiting]

An exploit is a program, or piece of code, designed to find and take advantage of a security flaw or vulnerability in an application or computer system and application of this exploit to attack a system is call exploitation or hacking.
		
### [Exploitation process ]
		    (will explain with the current example)
		
### [Exploitation process executed in Be-Secure]
			
### [Example exploitation method using, Drupal  8.6.5]

  
## Identify the patches and test patches.
### [What is a patches]
A patch is a software update which basically intended to fix bugs or vulnerabilities.
		
From <https://www.techopedia.com/definition/24537/patch> 
		

### [How to develop patches]
### [Be-Secure method of generating patches] 
### [Push patches to a Git repository manager application]


## Update the BeSman environment with patch fixed application.

     [How the patch will automatically update.]

       [General method for Updating patch in Be-Secure]

              [Points to be explanded]

              -> The environment script will check the patch availability for that specific version of the application]

              -> If the patch available then it will fetch it and update the env script  with reference to the patch.]

              -> Next time when install app, environment script will ensure the patch also to be installed.]




------------------------------------------------------------------------

Suggetions from arun:
what is besecure


how besecure
	how it besecure make opensource software secure 
	

red teaming activiy is looop active which alwayw work expose the vulenrbility

write playbook to use vulenrbility to create a exploite

blue team relae patch based on the  explootie, vulneratibility.



why
importence:



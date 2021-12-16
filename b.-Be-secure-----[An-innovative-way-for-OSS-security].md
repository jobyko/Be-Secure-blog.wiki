### A broad approach for solving OSS security puzzle 

There are mainly 5 stages with which Be-Secure ensure OSS security.

     1. Setting up an environment integrated with tool/application under focus. 
     2. Scan application with various open source tools with aim of getting CVE.
     3. Exploit the application based on the vulnerabilities.
     4. Identify the patches and test patches.
     5. Update the BeSman environment with patch fixed application.

With these step an open source software security is being ensured. Based on the tool/application the approach will change drastically even thought the steps remains the same. 

### Steps in Details 

1. Setting up an environment integrated with tool.
*         [How a tool become a BeSman environment]
*         [What are the advantage of converting the tool to  a BeSman environment.]
*         [What all will components will be there in that environment]

2. Scan application with various open source tools with aim of getting CVE
*        [What is a vulnerability]
*        [Type and name of common scanning tool and its features]
*        [Currently used tool in be-secure]
*        [Snyk - an introduction.]

3. Exploit the application based on the vulnerabilities
*       [What is exploiting]
*       [Exploitation process ]
*       [Exploitation process executed in Be-Secure]
*       [Example exploitation method using, Drupal  8.6.5]

4. Identify the patches and test patches.
*       [What is a patches]
*       [How to develop patches]
*       [Be-Secure method of generating patches] 
*       [Push patches to a Git repository manager application]

5. Update the BeSman environment with patch fixed application.

       [How the patch will automatically update.]

       [General method for Updating patch in Be-Secure]

              [Hints]

              -> The environment script will check the patch availability for that specific version of the application]

              -> If the patch available then it will fetch it and update the env script  with reference to the patch.]

              -> Next time when install app, environment script will ensure the patch also to be installed.]

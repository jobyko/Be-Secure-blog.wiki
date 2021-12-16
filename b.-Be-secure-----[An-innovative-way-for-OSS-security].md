1. Setting up an environment integrated with tool
	environment will be a role

2. Scan devices with various open source tools with aim of getting cve
	-> what is a vulnerability
	-> type and name of common scanning tool and its features
	-> Currently used tool in be-secure
	-> snyk - an introduction.
3. exploit the app based on the vulnerabilities
	-> what is exploiting.
	-> process of exploitation.
	-> example exploitation method
eg. Drupal  8.6.5
4. Identify the patches and test patches.
	-> what is a patches
	-> how to develop patches
	-> push patches in the remote GCP instance
5. update the besman environment with patch fixed application.
-> how the patch will automatically update.
-> The environment script will check the patch availability for that specific version of the app
-> if patch available then it will fetch it and update the env scr  with reference to the patch.

-> next time when install app, environment scr will ensure the patch also to be installed.
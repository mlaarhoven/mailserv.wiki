Mailserv versions are divided from the OBSD versions and are stored in git branches. 
The names of branches are same as the versions of OBSD.

**Supported versions**

Mailserv supports following versions of OBSD: **5.9**. During Mailserv installation the suitable branch is selected automatically by the [install](https://github.com/mailserv/mailserv/wiki/Install-script-details) script.

Currently are available following Mailserv git branches:

Latest Stable branches:
* 5.9  (Mailserv59 OBSD5.9) 

Development branches: 
* devel  (development branch currently still for OBSD7.3)

Old branches (not maintained):



**Editing Note**

In case you need to check or edit the code you have to switch to the suitable branch of your Mailserv.
f.e. if you have OBSD5.9 then you have to switch to the branch named 5.9

`#cd /var/mailserv`

`#git checkout -b 5.9 origin/5.9`

to list all branches use 

`#git branch -a` 
 
# Frequently Asked Questions Page

The purpose of this page is to share issues other developers have run into either with the platform or the specifics of their deployment. It is meant to supplement the issue tracking in github.

## Table of Contents
[1. Problem installing VOLTTRON on BeagleBone Black](#beagleboneblack)

[2. Can VOLTTRON be made to build any faster?](#fastbuilds)

***

<a name="beagleboneblack"></a>
1. **Problem installing VOLTTRON on BeagleBone Black**

The following error message (or similar) is generated when I run the “python2.7 bootstrap.py” command to install VOLTTRON on a BeagleBone Black

`
Searching for BACpypes>=0.10,<0.11
Reading https://pypi.python.org/simple/BACpypes/
Download error on https://pypi.python.org/simple/BACpypes/: [Errno 1] _ssl.c:504: error:14090086:SSL routines:SSL3_GET_SERVER_CERTIFICATE:certificate verify failed -- Some packages may not be found!
Couldn't find index page for 'BACpypes' (maybe misspelled?)
`

Note: This error will be generated for every package that tries to be installed from pypi.python.org/simple. BACpypes was just the first one it encountered. The full error message is attached if that is more helpful.

**Solution**

It is very possible that the ssl certificate is failing because the hardware clock on your BeagleBone is not set to the current time. You may check this by typing “date” into the command line in any directory. If the correct time and date does not appear, there are two methods to update it to the current time. The first (easiest) requires you to perform a command every time the BeagleBone Black is powered on. The second (more difficult) is a one-time fix. 

(1)	Enter the greyed text into the command line as a root user. (Note: This did not work for me using SSH because of NREL’s extensive hardwired security measures. Others may have no problem.)
root@beaglebone:~# ntpdate -b -s -u pool.ntp.org
If you are still having trouble, consult Derek Molloy’s instructions at the link provided in option 2.

or

(2)	Follow Derek Molloy’s instructions [here](http://derekmolloy.ie/automatically-setting-the-beaglebone-black-time-using-ntp/), to make the BeagleBone Black update its clock automatically when it is powered on.  


<a name="fastbuilds"></a>
2. **Can VOLTTRON be made to build any faster?**

Yes. See [Speeding Up VOLTTRON Builds](Speeding-Builds "wikilink").
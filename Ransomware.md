# Reflection

I was put in charge of setting up an environment along with testing the software after it was done.  I tried to help with the coding too but it ended up being too confusing with more than 1 person so Ethan did the coding.  For the environment, I used the sec-480 environment and put 2 Windows 10 machines on it.  I left everything default and installed Windows 10 Home since that would be a very practical senario for this.  Once everything was setup, I did disable the real time protection in Defender to make sure that the software would run.  I added a 2nd hard drive and formatted that along with creating a few files and folders as if it was in use.  I then ran a test with the software and was able to encrypt and decrypt the files.  The big thing to pay attention to is that if there is no ability to copy and paste the key into the decryption, double check that it is right.  I ran into one issue where I must have typed it wrong and nothing was quite right.

# What I Did

I installed Windows 10 Home for 2 VMs with the default settings

I did have to log into my Microsoft account on one since I did have internet setting one up but not the other

I then installed PyCharm on the attacker machine since the entire project was done in Python and the listener was still a .py file

On the victim machine, I downloaded the programs for encrypting and decrypting along with EaseUS ToDo Backup which is a backup tool for drives

I then created a second drive and formatted that and gave it the drive letter E:\

I then made it look like a used drive by creating a few files and folders

# Testing

## Test 1

Ran the listener on the attacker machine

Ran the encrypting program on the victim

Found the decryption key in the attacker machine

Ran the decryption tool

Put in the decryption key

## Test 2

Re encrypted using the encryption key

Ran the recover function in the backup program to show that functioning

# Videos

[Demo](https://drive.google.com/file/d/1_V_LyjIbIKcYtQbs4tHWahUWv9_Q4fS9/view?usp=sharing)

[Code Walkthrough](https://drive.google.com/file/d/11nG4p8s1ZlWL_YhRfnNKvJkEDjACtXty/view?usp=sharing)
# Setup

2x Windows 10 VMs

1x Xubuntu VM

All were fully updated as of 11/4/2021

1 of the Windows VMs had Cryptomator installed on it

the Xubuntu had samba installed on it with a fileshare added to it

smb.conf added:

[440NAS]

comment = 440 NAS

writeable = yes

browseable = yes

path = /External

create mask = 0777

directory mask = 0777

public = yes

guest ok = yes

# Testing

I setup a Cryptomator vault on the desktop

I then created a test.txt file on the windows machine that had Cryptomator

Once the test file was in, I locked the vault and transfered it to the file share

I then used the other windows machine to try to get into it with no luck (it was secure enough for windows alone to not let a user into it)

I tried opening it in Notepad to see if it would even give a list of the files in it and it did not.

I then installed Cryptomator on the other machine and after dragging the folder to the desktop, opened the vault file and unlocked it

It showed the test file so everything had transfered to the network share from the first Windows VM

## Video

[Test Video](https://drive.google.com/file/d/1OIQwra-u74ROLvYVxpIgySdTg43JfYnh/view?usp=sharing)

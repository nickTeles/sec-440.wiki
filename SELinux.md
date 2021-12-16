# Issues

# What I did

`sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans`

Deliverable 5.  What was it?  Based upon the copy operation, what can you conclude happens during a copy?

There are a few things that happened.  The file went from system_u to unconfined_u along with changing from etc_t to httpd_sys_content_t.  The file also looks like it was forwarded to rocky-release originally but with the copy, that is not the case anymore.  The original file is also given 777 permission whereas the new file is not.

6a.  What is the selinux type associated with your moved file? 
 
It is unconfined_u:object_r:user_home_t so it held the same association as it did before the move.

6b.  What happens to the selinux context when you move a file?

It stays with the file.

`sudo nano /etc/selinux` change mode to permissive

`sudo nano /etc/httpd/conf.d/userdir.conf`

change UserDir disabled to UserDir enabled

uncomment UserDir public_html

restart httpd

`sudo nano /etc/ssh/sshd_config`

change Port 22 to Port 2222

`semanage port -a -t ssh_port_t -p tcp 2222`

`sudo semanage login -a -s user_u regularuser`

`sudo semanage login -a -s user_u guestuser`

# Screenshots

![](https://user-images.githubusercontent.com/54775517/145847398-6377893d-d2e1-4c26-bc37-18d76d539dfc.png)

![](https://user-images.githubusercontent.com/54775517/145860846-3b042f50-f6bf-4a90-be11-d958ed9bb01d.png)

![](https://user-images.githubusercontent.com/54775517/145861119-de6ed9bc-b487-4e80-a8ea-f254c5159ede.png)

![](https://user-images.githubusercontent.com/54775517/145863480-106df072-3ae6-4ad3-a61e-507c8f16b1e5.png)

![](https://user-images.githubusercontent.com/54775517/145874800-a389aedb-fdd0-42d7-a91e-5394196daea5.png)

![](https://user-images.githubusercontent.com/54775517/145874800-a389aedb-fdd0-42d7-a91e-5394196daea5.png)

![](https://user-images.githubusercontent.com/54775517/145877020-441e59fc-7855-49bb-a3c0-1e77acdc0784.png)

![](https://user-images.githubusercontent.com/54775517/146286103-83276dba-a542-4ba4-a4c6-9fa184ccf138.png)

![](https://user-images.githubusercontent.com/54775517/146289865-de2bce38-1a99-40d4-8164-ef6ebca7316a.png)

![](https://user-images.githubusercontent.com/54775517/146291514-ab227eae-6129-4284-9d7b-6550d95d63c1.png)

![](https://user-images.githubusercontent.com/54775517/146293500-b362274e-1824-4972-bda4-fa432d22089f.png)

![](https://user-images.githubusercontent.com/54775517/146293991-dda15be6-748b-4608-8671-24aac87b6aa1.png)

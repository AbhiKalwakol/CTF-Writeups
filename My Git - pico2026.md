
![[7121e20ef74dd1b2ca3e65f3a86143a8bf79c0788472222cea69bd1577c6dfd0.png|515]]


# Given command to download repo and a password

**Downloading the repo using the password gives us a README file**

kali@kali:\~$ git clone ssh://git@xebec.cylabacademy.net:14098/git/challenge.git

Cloning into 'challenge'...

git@xebec.cylabacademy.net's password: 

remote: Enumerating objects: 3, done.

remote: Counting objects: 100% (3/3), done.

remote: Compressing objects: 100% (2/2), done.

remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0

Receiving objects: 100% (3/3), done.

kali@kali:~$ ls

challenge  saved_files

kali@kali:~$ cd challenge/

kali@kali:~/challenge$ ls

README.md

# Reading the readme file


kali@kali:~/saved_files/challenge$ cat README.md 

If you want the flag, make sure to push the flag!

Only flag.txt pushed by ```root:root@academy``` will be updated with the flag.

GOOD LUCK!

# Creating the flag.txt file


kali@kali:\~/saved_files/challenge$ cat > flag.txt

hello

kali@kali:\~/saved_files/challenge$ ls

README.md  flag.txt 

kali@kali:\~/saved_files/challenge$ cat flag.txt 

hello

# Configuring username and email with the given ones


kali@kali:\~/saved_files/challenge$ git config user.name root

kali@kali:\~/saved_files/challenge$ git config user.email root@academy

# Committing and pushing flag.txt

kali@kali:~/saved_files/challenge$ git add flag.txt

kali@kali:~/saved_files/challenge$ git commit -m "hello"
[master e853043] hello

 1 file changed, 4 insertions(+)
 create mode 100644 flag.txt
 
kali@kali:~/saved_files/challenge$ git push

git@chatelaine.cylabacademy.net's password: 

Enumerating objects: 4, done.

Counting objects: 100% (4/4), done.

Compressing objects: 100% (2/2), done.

Writing objects: 100% (3/3), 265 bytes | 265.00 KiB/s, done.

Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)

remote: Author matched and flag.txt found in commit...

remote: Congratulations! You have successfully impersonated the root user

remote: Here's your flag: <font color="#00b0f0">academy{######flag-redacted#######}</font>

To ssh://chatelaine.cylabacademy.net:35171/git/challenge.git

   0afb83e..e853043  master -> master

kali@kali:~/saved_files/challenge$ 

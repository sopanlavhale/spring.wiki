
[git](https://www.liquidweb.com/kb/install-git-ubuntu-16-04-lts/)

apt-get update

apt-get install git-core

git --version

git config --global user.name "testuser"

git config --global user.email "testuser@example.com"

cat ~/.gitconfig

git config --list

**If clone Issue**

**Warning: Permanently added the RSA host key for IP address '192.30.253.113' to the list of known hosts.Permission denied (publickey).fatal: Could not read from remote repository.Please make sure you have the correct access rightsand the repository exists.**

**ssh-keygen -t rsa -b 4096 -C "your_email@example.com"**

Copy the output of cat id_rsa.pub

Paste the above copied outpur into your Github profile -> Settings -> SSH and GPG Keys -> Add new SSH key


mvn install:install-file -Dfile="jar path" -DgroupId=com.paytm.pg -DartifactId=checksumKit -Dversion=0.0.1-SNAPSHOT -Dpackaging=jar



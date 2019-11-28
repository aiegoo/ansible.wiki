# Pilot test on the automation prototype (collection of yml ini files and prerequisites)
©️ tonylee@falsto.com ⚗️ MIT license
❗️ this has been collection of 90% snippets publicly available through google search and courses I took from Udemy, Sololearn and contributions made generously from my friends such as aliased dee-dee, dyausp and Tarique from github community and 10% of my original codes.

## prior requisite settings on 

We need to configure three kinds of machines 

1. Master Server (M)
2. Deployment Servers (X, Y, Z, etc.)
3. Development Machines (A, B, etc.)

[//]: # (sudo apt update $$ sudo apt install software-properties-common $$ sudo apt-add-repository --yes --update ppa:ansible/ansible $$ sudo apt install ansible)
where M, X, Y, Z, A, B, etc. refer to the IP addresses of these machines respectively.

### 🏁 on master, create a repo ☄ git clone --bare git@github.com:/aiegoo/ssauto3.git ssauto3
:one: cd ~/repos $$ git clone --bare

### on master, clone the playbook repo from your private repository (aiegoo/ansible)
:two: cd ~/ $$ git clone git@github.com:aiegoo/ansible  $$ cd ansible

### on master, configure yml and ini files to setup access, server ips etc.
:three:1. [ini](https://github.com/tonyrhee/ansible/blob/master/playbooks/inventory.ini)
2. [yml](https://github.com/tonyrhee/ansible/blob/master/playbooks/roles/git_update/defaults/main.yml)
3. [.sh file](https://github.com/tonyrhee/ansible/blob/master/playbooks/server-update-ansible)
4. [post-receive](https://github.com/tonyrhee/ansible/blob/master/post-receive)

### from master, run ssh copy id to target servers (slaves)
:four: ssh-copy-id -i ~/.ssh/mykey user@host

### make sure all servers are connected on ssh creds. That's all!!
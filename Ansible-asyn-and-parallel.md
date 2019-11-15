### Challenge your way through system architecture and network engineering HOOOooray Cisco

## Master: Now on webhooks  in addition to shell scripting running to command all the slaves :clap:
Master server listens on port 8000 and receives a JSON object in a form of a POST request. Once triggered or invoked by a cli such as git tag, git push , git release and so much more.


---
### how to start Ansible
> installation procedure

- [ ] python install pip
- [ ] pip install ansible
- [ ] exit
- [ ] ssh to the server again on the key-based login (ssh-keygen and private and public key is required)
- [ ] ansible all -i ip, -m ping
- [ ] cat .ssh/authorized_keys
- [ ] sudo su -
- [ ] less /etc/sudoers.d #### user rules for ubuntu ubuntu ALL=(All) NOPASSWD:All /et/suder.d/90~cloud.init-users(END)
- [ ] ansible all -i web01, web02, web03, web04 -m command --args 'uptime'
- [ ] ansible all -i web01, web02, web03, web04 -m command --args 'sudo apt-get install -y apache2'
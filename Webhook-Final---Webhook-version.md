# [a way to the production server]
### How to Automatically Deploy from GitHub to Server using Webhook 
:1234: spinning head after all days and nights.. finally here's a couple solution. <br>
:checkered_flag: How to deploy my code to the production server??? :last_quarter_moon_with_face:

⚠️ be a root or else you should be an expert in everything you do afterward.

1. copy a ssh uri for your github repo
2. ```sudo apt update -y && sudo apt upgrade -y```
3. Go Programming Language a prerequisite for installing Webhook
```
wget https://dl.google.com/go/go1.11.4.linux-amd64.tar.gz 
sudo tar -C /usr/local -xzf go1.11.4.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
```
4. go get github.com/adnanh/webhook
> this will create the following path and directory; ~/go/bin/webhook
5. directory structure of 
```
mkdir ~/webhooks
mkdir ~/webhooks/your repo name
touch ~/webhooks/hooks.json
touch ~/webhooks/repo anme/deploy.sh
chmod +x ~/webhooks/repo name/deploy.sh
```
6. hooks.json where configuration and routing data are to be held
```
[{
    "id": "your repo name",
    "execute-command": "/root/webhooks/repo name/deploy.sh",
    "command-working-directory": "/root/deployed-site/",
    "response-message": "Executing deploy script...",
    "trigger-rule": {
        "match": {
            "type": "payload-hash-sha1",
            "secret": "The Returners",
            "parameter": {
                "source": "header",
                "name": "X-Hub-Signature"
            }
        }
    }
}]
```
> - id: the unique name that will be used in the endpoint URL
> - execute-command: the script to execute when the endpoint is invoked
> - command-working-directory: the directory to be in when execute-command is run
> - trigger-rule: an optional property that we’ll use to secure the endpoint via secret passphrase
:baby_symbol: use the absolute path -- i figured this the hard way.

7. deploy.sh command to update from the github  :hammer: Mr. LEE JungHO..  i got this!!!
```
#!/bin/bash

git fetch --all
git checkout --force "origin/master"
```
> git_hook.py
```python
from flask import Flask, request
import json

app = Flask(__name__)

@app.route('/payload',methods=['POST'])
#@app.route('/',methods=['GET'])
def foo():
   #data = json.loads(request.data)
   #print (data)
   return "OK"

if __name__ == '__main__':
   app.run(host='0.0.0.0', port=8000)
```


8. fire up webhook   :100: Hooked on github
```
/root/go/bin/webhook -hooks /root/webhooks/hooks.json -ip "your ips" -verbose
```
> you should be able to see the serving .... with url with id.. from the hooks.json

---
this is totally a bugger as it never occurred to me this sophistication is necessary
---
1. cd to your working directory (change into the repo folder)
```
git init
git remote add origin git@github.com:githubid/repo.git
```
2. cat ~/.ssh/id_rsa.pub | xclip or whatever
3. go to github settings and deploy keys :1st_place_medal: add as many keys for each production servers
4. go to the webhook and click on new or add?
5. playload URL is the endpoint being listened by Webhook (i customized using port and sockets :prince:)
6. Enjoy it Find it there in the terminal running Webhook

:100: Tips that bugged me.. thanks Tarique for proving that you are not wrong and I am not wrong either.
- using the absolute path for the hooks.json configuration values
- not making deploy.sh an executable file
- accepting the SSH connection the first time GitHub and the server interact
- using the wrong shebang in the bash script

### AWS server
-- keep the ssh configuration close to what I created in the issues... check it out.. :important:

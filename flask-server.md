
# flask master slaver server management
- [flask master slaver server management](#flask-master-slaver-server-management)
    - [Master:](#master)
    - [Slave:](#slave)
    - [An example of how this works:](#an-example-of-how-this-works)
    - [source codes from the master and slave servers](#source-codes-from-the-master-and-slave-servers)
    - [Nutshell:](#nutshell)
    - [/usr/bin/ on master](#usrbin-on-master)
    - [/bin/ on slave](#bin-on-slave)
    - [/slave/](#slave)
      - [how to configure MASTER SLAVE setup](#how-to-configure-master-slave-setup)
  - [linuxtechlab](#linuxtechlab)
 
      - [how to configure MASTER SLAVE setup](#how-to-configure-master-slave-setup)
  - [linuxtechlab](#linuxtechlab)

### Master:

On the Master server, there is just one command: server-update.

server-update command takes one argument: a repository name.

When you run server-updat, it will look at a list of slave servers in [slave-list](##list).

For every entry in that list, the server will send a GET request to the target address with a GET parameter which will be the repository name. For example:

server-update hanuman

That command will tell every slave server on the list to run an update on the hanuman repository.


### Slave:

Slave servers are configured to run a Flask application which sits idly until it receives a GET request.

After the slave receives the GET request, it will take the repository name as a parameter, remove the local repository under that name, if it exits, and do a fresh git clone on the target repository.

To do that, a shell script named slave-activate exists on the slave server. It is under /bin/slave-activate

When a GET request is received by the slave, it will pass the repo name as the parameter to slave-activate.

For now, the only repository available is `https://github.com/aiegoo/`.

### An example of how this works:

1. Slave receives a GET request with the parameter repo=hanuman
2. Slave opens a new thread and runs /bin/slave-activate hanuman
3. slave-activate removes any repository under that name, for example ~/repos/hanuman
4. slave-activate clones into https://github.com/aiegoo/hanuman.git
5. slave-activate stores the clone in ~/repos/hanuman

To run the slave Flask server, it is necessary to first activate the virtual environment it lives in. Currently, the command for that is:

### source codes from the master and slave servers

source Slave/bin/activate

After you have activated the Slave environment, you can change directory to Slave:

cd Slave

And run:

python3 slave.py

OPTIONALLY it is possible, for testing purposes, to serve a file via the slave. You can do that by adding a parameter to the command line. For example:

python3 slave.py /root/repos/hanuman/index.html

This command will both listen for incoming GET requests from the Master server for updates AND it will serve a web page of your choice. Be warned that the slave is on an experimental Flask server and should not be used for production.


### Nutshell: 
:100: 
Master server broadcasts a signal to all of the slaves that they should update from a github repository using the command server-update.

Slaves receive the signal, remove the existing repository under that name and cloning into it again, thus updating it.


### /usr/bin/ on master

```bash
#!/usr/bin/bash

conf_file="/etc/server-update/slavelist.txt"

while IFS= read -r line
do
        echo "Updating slave on $line";
        curl "$line/get/?repo=$1"

done < "$conf_file"
```
### /bin/ on slave
```bash
#!/bin/bash/
rm -rf "$HOME/repos/$1"
git clone "https://github.com/aiegoo/$1.git" "$HOME/repos/$1"
```

### /slave/
[file link](https://github.com/aiegoo/ansible/blob/ansible/slave.py) \

[//]: # (import plugins has been omitted in below)
```python
app = Flask(__name__)

@app.route('/get/')
def run():
    try:
        repo = request.args.get('repo')
        subprocess.Popen(['scripts/slave-activate', str(repo)])
        return("Updating repository: " + repo + "\nSuccess!\n")
    except:
        return("Could not update " + repo + "\n")

@app.route('/')
def default():
    try:
        with open(str(sys.argv[1]), 'r') as file:
    	    contents = file.read()
    	    return(contents)
    except:
        return("Cannot serve " + str(sys.argv[1]))

app.run(host='0.0.0.0', debug=False, port=9999)
```
---
>
#### how to configure MASTER SLAVE setup
[linuxtechlab](https://linuxtechlab.com/configuring-redis-master-slave-setup/)
---
##list
/etc/server-update/slavelist.txt
> http://206.189.85.199:9999

##repository variable
> https://[username]:[password]@github.com/[username]"

##/git/repo/hooks/post-receive
```
#!/bin/bash
rm -rf /srv/web/*
git archive master | tar -x -C /srv/web
```

```
chmod +x /git/repo/hooks/post-receive
```

##update options
1. replace
```
#!/bin/bash
STAGING=`mktemp -d`
git archive master | tar -x -C $STAGING
rm -rf /srv/web
mv $STAGING /srv/web
```
2. swap instead of delete
```
#!/bin/bash
STAGING=`mktemp -d`
SWAP=`mktemp -d`
git archive master | tar -x -C $STAGING
mv /srv/web $SWAP
mv $STAGING /srv/web
rm -rf $SWAP
```
3. syn or rsync
```
#!/bin/bash
STAGING=`mktemp -d`
git archive master | tar -x -C $STAGING
rsync -a --delete --remove-source-files $STAGING /srv/web
```
### links and materials shared in the chat;
[ansible ref article](https://medium.com/@rossbulat/ansible-automating-app-build-and-deployment-from-a-github-repository-7d613985f686)

07 NOV 2019 · 8:09 AM
linux migration
Tony L. created a milestone
Milestone: 'Initial Milestone'
Amount: $ 20.00 USD
09 NOV 2019 · 4:38 PM
Tony L. released a milestone
Milestone: 'Initial Milestone'
Amount: $ 20.00 USD
10 NOV 2019 · 6:44 AM
What do u think about the article?
hello?
you didn't give me a feedback on the article.
I guess you are fast asleep
10 NOV 2019 · 6:46 PM
I gave you feedback... Maybe it didn't get through... Let me check. Your feedback would not be visible on my page if I didn't. Both parties need to provide feedback, and only then can feedback be seen
Yep, I gave my feedback

Screenshot from 2019-11-10 10-46-31.png
Screenshot from 2019-11-10 10-46-31.png
C
I think we have time now, if you are not busy, to tell me about that application you need help with in your company
you got through the article?
I talked about feedback for the job. I am familiar with Ansible and how it works
I need your opinions on it however
C
Like, for example, why do you think, or has someone told you, why this application of yours could not be moved
you lost me
C
You said that you have an application which you need my help with. But, that application cannot be moved for some reason. Or, that is what people told you. You said you needed my help with that. So, I am interested in hearing about it
I deleted the server today.
C
?
and reinstalled it and configured in the server you worked on.
I will give you the url and it's complete and can talk about it,, and check if it is true
Check if what is true?
C
Now you lost me
you are talking about one of my app I have developed and installed in the server we just moved from
C
Okay, I gotcha
the app can't be moved because it resides in the server it came with.. say Centos.. with specific version and configuration
you should check their documentation
C
I just read the article. It is literally just Ansible
go check freepbx.org sangoma.com,, which manages the system (blsd or something.. license type"
C
OOooh
that article is nothing to do with what I am saying
now.
it's what I want you to do during the weekend.. for automation... you seem to be determined not to listen to me
C
I know about Freepbx, let me see about the other one
then.. why are saying what you said just when you started chatting to me
you lost me there.
what do you mean?
i just got home.. and need to refresh and be fed...
so give me a couple of hours
Sure
So just to clarify
C
You need help with Asterisk and Freepbx?
it's done..
it will be up and running in an hour or so...
Okay, so what DO you need help with? Automating the install process?
I am trying to listen to you, it is just that I cannot catch every single thing when a blast of information is coming my way
Sorry
C
Anyways, talk to you later when you get some rest
okay
thanks
but I want exactly what the articles says
C
One step at a time
i am here
C
Welcome back
hello..
strange... there is a lagging time between messages here.. I hear the beep, but nothing on the screen
until I enter someting
if you are not in a talking availability.. i'd rather go to bed
Better do that
C
Talk to you later then
11 NOV 2019 · 3:34 PM
Let me know when you have time to talk
I have time right now
C
Good morning, and all
I am going home
Can u read what i have in git wiki?
Then we can talk
github. aiegoo/ansible/wiki
I told you, i have
C
Its just ansible
I just created ,
I need a keyboard
C
You already sent me an Ansible article about deployment, which I told you was just... Ansible
Okay. I will be home like in an hour
C
Nice website you have there
Lets talk then
Sure
C
On a side-note... I was thinking of doing a simple project in C#, just so I have something to do.

For now, I am calling it DeeDee's Netbox, and it is basically a GUI application which you can use to troubleshoot network problems, such as misconfigured addresses, checking if hosts are up, etc.

I was wondering if you, for example, would ever use such a thing on, for example, Windows. Since I know there is a lack of Windows tools for system/net administrators
Sure
Sounds just right for me
Wireshark?
Not really, that is for network monitoring. I am talking about ip calculators, cidr to netmask and vice versa...
But sure, that could be added also
Wireshark support and whatnot
C
I was thinking of also building my custom Linux OS for repairing damaged systems, much in the line of System Rescue CD, since I find that all other Rescue CD-s are either bloated or lacking.
What does this do?

ACDC_Config.zip
Let me see
Its a C# application written in Mono, a cross-platform, open-source implementation of .NET Framework. It seems to be a web application of sorts
C
Or at least has web functionalities embedded into it
Unity app sync with hd
I supposed so. It has Unity bindings and also Unity uses Mono
C
Why do you ask if you already know the answer smile emoji
I am a pm to this project.. creating a unity app for las vegas 2020
with lots of hardware connected to it
we are doing it in C#,
it's very intense and consuming
Yeah, well, that is how it is with C# and all other Java-esque trash languages
C
Sorry, not trash... "Verbose" is how they call it these days
so.. i am home now
we can talk ...
finally
first of all I want to reenact what the article explains
https://medium.com/@rossbulat/ansible-automating-app-build-and-deployment-from-a-github-repository-7d613985f686
eventually this one.. but for tonight.. I'd like you to help me with this..
https://github.com/aiegoo/ansible/wiki
so that we can trigger the AutoInstall.sh to do the job
on the server, I designate
issue... ssh and httpd server on the target.. so that I can view a certain app from the browser
hello???
Sorry, I was at lunch
C
Let me read what you sent
okay
I am still getting a page not found on that project /aiegoo/ansible/wiki
C
Okay, so this needs to happen tonight?
ohh
hold on
You can do this very fast, but it is going to be very dirty
And will not require Ansible
C
If you need to do this tonight, we can do it my way
try again plz
how do you mean?
C
You need to deploy an application onto multiple servers, right?
yes
C
This is too complicated to be done in one day, let alone until tonight
but.. can we do at least what my wiki says.. and some more?
I am trying to do it with Playbook with ansible..
C
There is a simpler way.
okay.. I am all ears
This is not a half-day project
C
Okay. We host the app files on a machine, fetchable via http. You can use SimpleHttpServer for Python for that.

Broadcast a command to all of the servers to download the application files onto their machines and then extract/run it
so no github's webhook invovled?
C
We package the app in a tar format, which does not require any kind of additional packages installed.
how do you manage codes?
C
We package everything into a single archive and then just extract it onto the servers
for the sake of code management, github is required ...so is webhook
C
We can use git to pull the app code, if that is what you want
that's probably what we are doing at work.
remember.. this is a research
well, originally, I thought I could install Unity on the server.. so that we can bulil and run before deploying it.. but it's beyond me and you probably.
let's make it simpler and per your liking, but I need a basic ground to cover
C
Okay, so the wiki is not exactly complete. What I am getting out of this is that you need a bunch of servers to pull code and run it
yes that's the first step and worthwhile for tonight.
If the app is hosted on github, then that can be done by simply pulling it and building it
C
If not, then we can pull it as an archive
for other serious stuffs.. I am not aiming to finish tonight
C
Okay, so tell me your plan, how you want this to go? I don't know anything about the app in question or what it needs, so try to give me as many details as you can
more details?
instead of using Jenkins or Team City, I want to create an automation process ... which is what the article and my wiki are about
The project is a part of Unity. Do you use Unity for Personal or Enterprise use?
C
Nevermind the git stuff right now. You need to deploy a bunch of applications to a number of servers. We don't have time to fiddle with git right now
okay
what do you suggest
?
name the process and you name the price.. I will consider... but as always, i can't pay you much
C
Okay, I can help you with this one and we can bank it for later
so augment it now.. for tonight
I need a tangible result though
C
Is the zip file you sent me the entire application?
noooo
that's not anything to do with this
I just sent that to keep you occupied
To waste my time, in other words
I already have things I am occupied with
C
You know
haha.. you get to know what I am doing ...
but sorry if this was a nuisance
C
What is this application you need to deploy and which system are you planning to deploy it on? Linux? Windows?
for now.. nothing
our business has some apps I guess I can improve
with this automation
that's it
but we gets to some sophistication.. I will turn to you
C
So what exactly do you need to do until tonight then?
like what the article and my wiki says... dude .. you keep coming back to the starting point
that's the whole thing..
C
Because you keep wavering off to different directions and sending me unrelated things which have no connection to the task at hand
so what do you need to know?
it's all on the table.. since you are saying this is not a day's work.. I said, you can augmente it..
divide it according to your plan
but I said I need some tangible result
I need to know what needs to be done until tonight.

I asked you if it is the thing in the wiki, you said, no, not necessary until tonight.

I asked if it is deploying the app to multiple servers, you said yes, then said no, not really.
C
What needs to happen until tonight?
it's because you said github is unnecessary in a way
For deploying an app to multiple hosts, it isn't.
C
You can just host an archive of everything you need and have the servers pull it via http, using curl or wget
basically.. I want a master server with lots of slave server
my host is on my pc connected to githug
github has a webhook, which triggers the master server to pull and deploy to its slaver servers..
this is the idea... dude
C
Okay, thank you for explaining it
so what do you need to do.
C
So you need a bunch of slave servers to automatically pull code if something happens, like you pushing onto github
yeah~~~~
C
Okay, so which of these things are already done? Do you have a webhook ready? Do you have the slave servers up and running? etc.
let's do something... to trigger AutoInstall.sh to do the job
that's what my wiki is about.. I was trying to set it up
but I don't have the other resources ready yet.. which I hope you can do for me
on the server side..
i don't think you read this one... because it covers almost everything except for the php part
https://github.com/aiegoo/ansible/wiki/automating-git-events-with-webhook
What I can do is even better. I can write you an ssh program that will run on your master server and then broadcast a command via ssh to all of your slave servers to pull code based on some criteria
C
But in due time
yea... so I said.. you decide for tongght
you decide how far you can go .. let me know... how you want it..
at least.. I need you to trigger the AutoInstall.sh
We need a server running on each slave server which will accept the POST request and then trigger AutoInstall.sh when it receives a POST request from the webhook
We don't need to use PHP for that
Any web server, even Python, will do
C
You do a push -> Github sends a POST request to all of your slave servers -> Slave server receive it and then trigger AutoInstall.sh
sounds good
but I need one more addition
I need the server to be a webserver
C
Of course
so a web page should be views via a web browser
okay you are all good to go
what do you need?
C
I can create a simple python web server for you that will just activate AutoInstall.sh if it receives a POST request
i will provide a new empty server
which will be the slave
you can use our working server to be the master which needs to be connected to github on ssh
let me have any webhook settings you need me to configure.
C
You just need to configure webhook to send a, preferably blank, POST request to your slave servers, which will trigger AutoInstall.sh on there
it says payload url
C
That is the target
which can be the ip address or a file on the server
I need you to configure a package.json file with secrete ..
C
Exactly. So we will have github, basically ping out Web Server, which will, if pinged, respond with activating AutoInstall.sh
it's in the article. please read it
I will be working on the django app.. i want to publish through this process.
all night
are you good to go
C
It is not in the article... Github will send a JSON encoded object, sure, but we don't need any of that. We just need a way to ping out slave servers
can you creat a virtual environment on the master server?
Sure
But wait, Il be back in a bit
C
I need to do something around the house first
okay.. i will leave the other server's cred here
159.89.192.225
Ool5566
only 5566 is the number
C
I was thinking, what if we don't use webhooks at all
how do do it from my pc then?
web action?
Instead of using git, we use Python. We make a script that will push targeted directory onto Github and then broadcast POST requests to your slave servers. Once the servers receive the POST requests, they will pull from the Github repo and then build the project
We use this
C
https://pypi.org/project/python-git/
okay.. sounds good
you are my hero.. truly..
you are amazing
have some sort of documentation please.
I need you to keep.
sorry
about the other server
the one you got is the same server you've been working on
i got two ips connected to the server
here's the other one
206.189.85.199
I need you to give me your public ssh key.. id_rsa.pub
C
Later, need to set up the project first
so that I will put you authorized keys
okay
Go to the server
I am on

159.89.192.225
and go to Pusher/Pusher
and check out Pusher.py
Try to use it to push a repository
For testing
If it works, we can add the broadcast to it
Pusher is the name of the venv i made for python3
C
for this project
okay..
gimme the command I will run
C
use python3 Pusher.py [path to repository] [repository name]
back up plz.. give me the cli input I enter
I just gave it to you
C
cd Pusher/Pusher
what should be the path
?
C
it should be where your .git repository is
you mean such as https://github.com/aiegoo...???
on the server?
C
If you have a git repository then it is a folder somewhere, and you need to target the .git file for that repository
okay
C
Tell me now, do you want to use github or git?
python-git
sure
C
Keep in mind that git is not the same as Github, and that everything this script does is based on your git configuration
that you will help to do right
me
C
That is why I am asking you where you want to push, onto github or...
to this server?
if not github, you mean to create python-git here in this server, right?
git is for source control, github is a website where you can push git projects onto
Do you want to use github?
C
Which git commands do you use to push?
github..
C
How do you push your repos?
let's try python..
~/repos/.... there are several of them connected to my github
C
Okay, then this should push your code there. The script just needs the path to the repository and the repository name
hold one
one
on
I didn't catch the command yet. slow down plz
Pusher.py ~/repos/oscar.. didn't work
command not found
should I do conda Pusher too?
source activate bin/
python3 Pusher.py [path to repo] [repo name
for example
and yes, you can do source Pusher/bin/activate
first
python3 Pusher.py /root/repos/oscar/ oscar
C
let me try
type the source part first
from HOME
C
source Pusher/bin/activate
i got it
C
or source /root/Pusher/bin/activate
can't open Pusher.py
what is the oscar repository name?
C
tells me
oscar
C
remote named oscar didn't exist
remote is oscar-eggs
https://github.com/aiegoo/oscar-eggs/settings/collaboration
C
Still nothing
I need to ls
https://github.com/aiegoo/oscar-eggs
C
Page not found
i checked it's working url
maybe I should put you on a collabo?
what is your github id?
Wait
Why don't we just use Github api
instead of Git
C
and we can push directly onto github
I need you to create something based on ssh
C
I don't have a github account anymore
then use the method you refer to
let's install python-git
Installed
C
withing the venv for Pusher
use this url
https://github.com/django-oscar/django-oscar.git
cd ~/repos/django-oscar
I don't want any complication with python-git
C
python-git just doesnt work
how come?
I think it is because of Conda and the environment. Because python3 on your server is only there as a part of Conda, and not a part of the system
Wait, let me think about this for a second
Again, I am telling you that git is NOT github, and that you cannot seamlessly load git repositories from github and vice versa through Python
Github has an API for python
C
That you can use to manipulate repositories
taths' what I am asking you about ..
Since that is the case, I reckon we can create a bash script instead of a python script that will utilize all of the tools more easily
C
Use git to push then use curl to send POST requests to the slave servers
are you asking me to do something?
Tell me, when you push from the command line
Which commands do you run?
C
simply go to the repo and then do git push?
git push origin [branch name]
but I'd like to use git push tag [tag #]
C
All of that can be made into a shell script
git push origin v1.5
version number is always different
[version or tag #]
go to the directory
GithubProj
ul see pusher.sh there
it will accept a command line argument
which is the tag
so it will do
git push origin [tag]
use it like
C
bash pusher.sh [tag]
okay
If it works, we just need to add curl functionality and a file that will list all slave servers to send requests to
C
And?
i don't get what you are trying to do..
but I will run the command
not a git repository
are you sure you know what you are doing?
C
I do, I am just trying to create the simplest possible solution for this problem
I will need to work on the django app to deploy
You are pulling my legs
C
If that is what you think then you should hire someone else. Plain and simple.
sometimes you sound shockingly insensitve
how do you expect me to tag along with you.. even if I don't know what you are doing???
C
I told you that this is too much work for something that should be done tonight and I didn't even have time to think about the problem. I guess you don't realize that just because you know something, it doesn't mean that I, consequently, know it to
I asked you to divide your work.. suitable for tonight.
but this is not that..
this is something like you don't have the plan
C
For tonight, I could create a script that you could use to push your projects and that will, after you have done so, broadcast requests to a list of slave servers
yes
I agree.. but can you do most of the work by yourself? and i will be here to help you.. here and there
whatever you need.. but give me some time to do my work too
C
Go do your work and I will do mine and il tell you when I am finished
kkk..
don't go pouting like a sissy.. yeah... keep on working.
what happen to Pusher directory?
it's gone
I added a "push" command and am working on it now
It will do
C
git push origin <tag>
okay
and you can use it
C
like so
from where?
go to /root/repos/oscar
C
and then do push
okay
C
I created a config file
you are a genius
where all the slaves
are gonna be recorded
If it works, it should print out, after pushing
"Pinging host a,b,c...etc."
C
It will read the file and then send a get request to each address
can you put that to a log file?
We are gonna make a small server
which will catch the request
and run a script on the slave server
Logs are for the end
for now, try to push onto your github repo
using the push command
C
so
you mean oscar-eggs?
yeah, sure
push [tag]
C
once you are in the repo directory
okay
It is equivalent to
push origin [tag]
or git push origin [tag]
C
It asks for your username
now I get out of Pusher env?
and such, which I don't know
yeah
that doesnt exist anymore
just type
C
deactivate
i got it
thank you
C
If it works, the output should be standard +

"Pinging host a
Pinging host b
Pinging host c
Pinging host d"
I've got a public key issue
with the github
could it be that I moved the repo from the other defunct syerver
?
C
Maybe
okay it's not connecting
i need to add a new ssh key to the github I guess
C
Sure. While you do that, I am gonna work on the slave servers
okay
And I am done
C
Slave servers work fine
which is the salve server?
I created a server in Flask which will listen for get requests and when it gets one, it will run a script on the server
Now, what is left is that we deploy it on our slave server
Set the slave server IP and port in the slavelist.txt file on the master server
and when you run push
it will ping our slave server
C
slave server will get the request and run a bash script on the slave server
can I change my git repo to something else?
this is very complicating.. as I am using both origin and upstream
I may break if I use git flow to this repo
Okay, let me modify the script then
There
Now you can use
push upstream [tag]
so new syntax is
C
push [name] [tag]
okay
git push upstream master
okay?
just do
push upstream master
push is the same as git push
C
in this case
no git
okay
C
git call is inside the script
okay
wow
it says ping host a b c d
C
Does push work?
let me check my remote repo
C
If it works, then we are set
can I do it from different repo?
I will create a simple web page to a new repo..
which should be in another server to which I can access from the browser?
where does the pushed codes end up?
Do whatever you want. I am just telling you that "push" command
C
is equivalent to git push
from any repo?
C
it just has special finctionalities relating to our automation process
okay.. where did you put the codes?
cat /usr/bin/push
$1 is command line argument #1, for example
upstream
C
$2 is command line argument #2, for example tag, like v1.5
okay
The rest is yet to be implemented
C
When we get the slaves running
okay
C
give me the slave server IP
root@206.189.85.199
same passwd
C
Il tell you when to run the command
okay
If it works, you should see "Pinging host 206.189.85.199:9999"
C
And if it succeeds, it will say "Activated"
the django app won't be ready s... so I will choose a simpler webpage
okay
C
I don't mind that. I made a flask server to handle this
where is the flask server?
On the slave server
C
SLave.zip
are you going to create a webserver too?
Already did
excellent
It works
Now wait
Slave server is running
C
Now, if you push, the script will ping it]
so push
yes
And if you get message that says "Activated" means that it is working
C
For me it works
hold on
C
You did it
yeah
I can see the output
C
!
it says so
That means we just need a script on the other side
on the slave server
C
to do what you want
how about two things.. to trigger AutonInstall.sh
another to pull a repo to the server
we can access the web app from the browser
Wait
wait
wait
Just wait
we are so close
Come onto the slave server
C
206.189.85.199
i am in
cd Slave
nano slave.py
When you run "push" command
on the master server
C
this flask app will catch it
it's an empty file
and run slave-activate
Are you sure you got it right?

Screenshot from 2019-11-11 18-45-33.png
Screenshot from 2019-11-11 18-45-33.png
Anyways, when you run push, this app will activate and it will run "slave-activate"
And in "slave-activate" is going to be all of the pulls that the server is going to do
C
For now, the script just echoes "Activated"
i got it
C
But the gist is, we now have a way to broadcast commands to all slave servers
okay
C
Now, what do you want slave servers to do?
autoIntall..
for one thing
C
AutoInstall what?
pull from the same repo and deploy
the script you wrote
C
Okay, and which repo is that?
the one we push from the master server
That is going to take a bit to customize
But it can be done, sure
C
Do you have git configured on the slave server?
nope
not at all
C
Then how is it supposed to pull?
okay.. didn't think about it until now
...
Well, at least we have a good start
Master and slave servers are running
C
and they work
master is Centos
slave is Ubuntu
We could pass the repo name as a parameter to the GET request like

curl [server ip]:9999/?repo=[reponame]
And we could modify the master to broadcast the repo name
But overall, we did something good today and that is create a network for deployment
From scratch
C
Master and slave are talking to each other and we can add as many slaves as we want
yea.. I named you super hero.. remember?
I am not, I just studied this a lot
But thanks
Now, be sure to configure git on your slave server so we can have it pull whenever the master server pushes
We need to add that functionality
We can finish that by tomorrow
For now, have 1 slave and 1 master
C
But that can be expanded
okay..
C
Since there is no limit to how many slaves we can have
but we will finish the pull and web app thing today
C
So your job now is to configure git on the slave server
i am doing it
C
And try to see if it works, by pulling a repo
pull process should be automatic
when it recieves a trigger then it should begin pull process
it's working
i created an ssh cconection with github
so our repos should be ~/repos/
C
And I got the master server to pass the repo name as the parameter
so what should I do?
Lets try it
C
Tell me the name of the repo you want it to pull
let me choose one
if this works, then we it will pull a repo by name
Name any repo
On the slave, it will just do
git pull [repo name]
For now, at least
C
As always, one step at a time
okay
You got any repos you wanna pull?
C
Just for testing purposes
okay
i got it
hanuman
C
Says fatal, not a git repository
you want a fullurl?
C
So far, in repos, you only have ansible
ohh.. that's not a webapp
C
Want me to try and pull ansible, just for testing purposes?
github.com/aiegoo/hanuman
nope.. this one
C
Dont we need to clone that one first then?
hold on
this is the big catch..
now I want this repo on my pc and github
when i push it i needs to be on the master
so i need a git action or configuration to do that
which should be the webhook comes in
C
I think the problem is that git can pull only onto local repositories
payload url
let's try that
https://developer.github.com/webhooks/
C
Wait, I think I got it
what do you mean?
do you need the hook to be the ip address or its subdirectory?
it can be json or x-www-form
Request URL: http://159.89.192.226
Request method: POST
content-type: application/x-www-form-urlencoded
Expect:
User-Agent: GitHub-Hookshot/f1003bc
X-GitHub-Delivery: 7c56b080-04b1-11ea-9cc2-2fa60b609ac9
X-GitHub-Event: ping
C
Webhooks just send POST requests, and they are literally what we are doing
can we bypass this?
I am trying to do it right now
If you want to pull, you need to set hanuman to be a remote repository on the slave server
C
then we can pull from it
it shouldn't be
you can't put your source codes on the slave
slave should be the receive from the beginning
Then it is better to clone than to pull
C
Is it not?
once clone
then.. update in the form of pull
actually... the master should clone it all the time.. to the slave
so master is the target.. or payloadurl
the master should pass the code to the slave
what does 405 server status mean?
it means method not allowed
C
I GOT IT
haha
great
Instead of pull and having to configure git on every slave
C
we just clone
how do you about it?
and if a new request gets in
we delete the old repo
C
and clone from the updated one
yeah
that was what I said.. right...
Yes, but not the same method
Here, you can try it
C
Beware, it is going to clone only from
how do we get to the master from my pc
?
C
your repositories
yup
that should be
but how do we get to the master repo from my pc, which would be the host
i am trying to trigger pull process using webhook.. but you want to bypass that
You will
here is how this works
Yes, I want to bypass that
We just made our own webhook
so
Here is how it goes
go onto the master server and do
push [repo name] [branch] [tag]
For example
push hanuman master v1.5
the script will send the repo name to the slave server
the slave server will then remove all repos under that name
and clone into it again
thus updating it
C
ANd that is how we bypass webhooks
i got it.. as i said we should do the coding on our master server
C
Of course
which is rare.. I mean we can do that.. but
C
This way you can keep everything on point and under control
unless you configure our host pc for that.. it wouldn't be wise to use the master server.. for any of the reasons.. it would be too risky
C
Don't worry, I made sure that everything is cloned for your repositories specifically
the master server needs to be aware of the tags, versions, such things..
That comes later. This is as much as we can do until tonight
C
So, wanna try it?
okay
do something like
push hanuman master v1.5
Or something
C
and it will be auto-updated on the slave
so I will clone one to the master server?
C
The slave cannot download from anything other than the aiegoo repo
how about the webserver on the slave ?
Yes
No, you will clone on the slave server
and push from master
When master pushes, slave pulls
C
That is the idea.. of course, we will add building and running apps to it later but for now, let us get this base set up
i cloned hanuman to ~/repos/
No need
go to the master server
and run something like
push hanuman master [tag]
or whatever you like
first argument is the repo name, without .git
second is branch
third is tag
first agument, repo name, is what is going to be passed to the slave
C
which it will pull from
no origin?
connection refused
C
which tag do you want?
o.1.0
tag should be a random
404 not found
C
on your github server
what do you mean?
I thin you need tags to be something like
v1.5
Or smthn
Like the version number
C
It is having trouble pushing tags for some reason
how do you go about it?
My typo
C
sorry
it got through
Yeah, I made a mistake
/repo=hanuman
C
instead of /?repo=hanuman
how do access it from the browser?
access what?
C
Those hanuman pages?
the hanuman?
yes
like live server
Well you gotta host them somehow...
C
Maybe we can make the slave host them
ip/hanuman or ip/repos/hnauman
Wait
C
Something is wrong with git here
it's working fine on my end
It is, but on the slave, i set the wrong directory
C
fixed now
one more thing.. there are two types of clone... one is called clone --bare
which is the version without any version control data in it
it would be appropriate to clone it that way to the slave server
but we can do this next time
two remaining job is to create a webserver on the slave .. and another is to trigger a sh to execute
let's finish it up
i need a couple of hours sleep.
FLask dynamically updates
C
So we can create a simple flask server to run on port 80
what does that mean?
C
Means if changes are made, they are instantly reflected
okay
C
Without needing to restart
great
hello?
Dimitrij????
GOT IT
go to http://206.189.85.199:9999/
I created that route to serve hanuman pages
and a /get/ route
to do the git stuff
C
Now if you push, it will automatically reflect on all of the slaves
okay
You happy?
We just created an automation solution just for you
C
In an afternoon
okay let me enjoy this...
C
Now, clone or clone -bare, it makes no difference to me
great job.. let's do the other stuff..
I am enjoying this also
Hell no
C
Ive been working at this for like the whole day
to execute the autoinstall.sh
C
It is already executing scripts
to target a file to execute..
The files is targeted
C
it is /bin/slave-activate
how do i do that?
The slave automatically does that
When you use the push command
C
on the master
our Autoinstall.sh is in the master server
but i don't think it will execute AutoInstall on the slave
You mean the Conda auto-installer?
C
Why?
yup
C
Why do you want it on the slave?
not exactly want..
this is how I set it up.. not for the repo to be transfered... to .. but execute a file from a trigger
that's the point.. closer to the point.
We can execute a file on a trigger
Why didn't you say so?
C
We can execute any file using the slave I wrote
how exactly do i do that?
Well first, you can stop telling me you want one thing and then ask another AFTER I have worked a whole day doing that one thing
C
Setting up git pushes and pulls just so you can tell me it is not important
you just focused on this thing. and didn' tpay attention to the other.
if you are feeling that way.. I don't know what to say
I just spent an entire day working on the master and slave server so you can automatically deploy your git applications and now you tell me that all I did was worthless and not important
C
How would you feel?
i didn't say taht
it says fialed .. connection refused
C
Because I killed it
I made a chage to a html.. and pushed..
And I killed the server
C
So it doesn't listen
push hanuman master v... failed
okay.
are working on something?
C
No, because I spent the whole day working on this
why is it coming back on?
C
Because I killed it
i don't know what to say
C
An apology or perhaps a compensation for a whole day of work would be a decent thing
and what are you doing?
ahh come on...
C
Right now, nothing
we are oceans and world apart.. don't do this
you are making me speechless
C
You just got a day of my work for free. And you are speecheless
If this is how you want it.. I got nothing to say... I asked you to . but you were the one not giving me one.. if you are holding this as a hostage???
C
Not really
i won't deal with a hostage-taker
Everything is still on the server
Just run it
C
duhh
thank you for your good work.. and without you, this wouldn't be possible
so all of my gratitude to you..
If I wanted to hold you hostage, I wouldn't need your server, so relax
C
I mean no ill will
but you should tread carefully in the internet world.. because we are almost inhuman there
As long as I get paid, i tread where I want
Now, if you need any more of my services, I am going to need a compensation
C
You just got a day of my work for free
ha
C
Because I like you
okay.. what do you want?
C
To be paid, like any other freelancer doing his job
name a fair price
For this job we did, the continuous integration and git and hosting pages and whatnot
What do you think
C
Give me an offer
you gotta give me some kind of documentation where codes live and how to run it.
C
I will, of course
and you gotta finish up with the last part, you seem to shhh away
C
That is for another time
I've got 50 in balance
you can have it
C
50 is okay, for the work done so far, documentation and setting up another Coda server on the Slave
please take care of the last one too..
C
Or we can do it another way
i may have a good show of it ..
C
A fair way, because I trust you
we are having a talk shop this afternoon
I will be presenting your work
50 for a job done so far + documentation
And you get the last part
C
as a bonus
kkk
Over the course of some time
C
Depends on how much I have it
make me smile.. good job.
it's better solution. than I think
we have 5 developers
C
But do not push me on the last part. I will work on it when I can, but I will work on it
okay
i got you..
ha.. what a night!!!
Feel free to create a milestone for the work done so far, if you want.

So far what you got is a master-slave architecture where the master can update all of the slaves
Through git
C
Which is, for one afternoon, a miracle
actually.. they offer direct payment
I wonder how it works
I have no idea
I get the money, you get the documentation on how this works
C
And everyone is happy
you got it
can you confirm it?
I need you change the trigger command from push blahblah to pull origin master
this is more logical
you pulling from the gihug to broadcast them to slaves
the server is not working yet
I got it
C
So instead of pushing, you want the slaves to respond to pulls?
i guess so
that's more logicall .. so that we will be keeping our repos on the master server as wayward station before broadcasting
Done
pull [repo name] origin [branch name]
C
or whatever
it doesn't seem to pull from the repo
http://206.189.85.199/
Really? It seems it does
We just ran it at the same time
C
and bugged it
what i mean I changed a title.. when I pull it should have reflected.....
wait
there's an error ..
Its not push now, its pull
pull [repo name] origin [master]
go to hanuman
cd ~/repos/hanuman
and do
C
pull hanuman origin master
i did
C
I did so too, and it worked
you are not listening again.
look.... I made a change to a code
then I pull .. the change should be pulled.. but before it reflects, it triggers the file transfer
so no update is made
also.. i don't think the pull command actually pulls from the remote repo
usually, git pull origin master...
C
Wanna go back to push then?
then logs of changes should be dsiplayed
C
You changed media.html?
there is an error
server is still dead
(base) [root@dimitr hanuman]# pull hanuman origin master
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (1/1), done.
remote: Total 3 (delta 2), reused 3 (delta 2), pack-reused 0
Unpacking objects: 100% (3/3), done.
From github.com:aiegoo/hanuman
* branch master -> FETCH_HEAD
Updating e087e58..b97564c
Fast-forward
media.html | 2 +-
1 file changed, 1 insertion(+), 1 deletion(-)
Pinging host 206.189.85.199:80
Activated(base) [root@dimitr hanuman]#
Server is alive
http://206.189.85.199/
C
I literally do not see the problems you are having
this is an automation
C
Yes... and when I pull, it automatically updates the slave
but we need to work on the codes from the server
wait

Screenshot from 2019-11-11 21-39-02.png
Screenshot from 2019-11-11 21-39-02.png

Screenshot from 2019-11-11 21-39-05.png
Screenshot from 2019-11-11 21-39-05.png

Screenshot from 2019-11-11 21-39-29.png
Screenshot from 2019-11-11 21-39-29.png
C
I am literally not seeing what you are seeing
https://user-images.githubusercontent.com/56853822/68566552-072bb100-049a-11ea-84e6-6e3f585b5e1c.png
from the image, we are webhook service, which is the master server
...
C
Yeah, that is what this is doing, except for the restarting the server part
we are pulling from the github for code udpates
That is why I said that the master should push
and slaves pull
You just said that it made more sense for the master to pull
So I made the changes
Now when master pulls, slaves pull
C
If you want to go back to pushing with master, then fine by me
the process is not working.
I can't pull from the git repo
i made a change .. git pull won't pull from the repo
And why did you do that?
I am turning it back how it was
C
Master pushes, slaves pull
we are not going to edit our codes in the master server
we will all work on different pcs
so it is imperative to pull from the githug repo
to the master server
C
Do you want the slaves to pull when master pulls or when master pushes?
aaahhh
the pull commands doesn't work any more
i made a change to a media.html
C
And I pulled it and it worked
i tried to pull the changes from the master server
it says.. up to date
C
You don't pull FROM the master server
how do we keep the codes then?
do we have to work our development on the server only?
C
Master pushes to github. Codes are on github. When master pushes to github, all slaves pull from github
that's what I mean.. a logical error
we will not work from the server..
we will be working on our own pc.
so the server needs to pull the changes
from what we are editing
C
Okay, so we just switch the roles then. What is the big deal
it's not a role change..
some command issue here.. how come git pull stopped working?
C
It didn't. If it did, how would I know, before you told me, that you updated media.html
I have changed the tile of media to tony...
and the changes is in the github.. I need to pull to the master server
but nothing happens
Because I already pulled it before you did, while testing
It is not going to pull twice
C
Tony, you are panicking. This is easily solvable
i changed Media to tony...
Media is still there on the server
Okay..
what I am saying .. is the regular git command, specifically git pull.. needs to be fixed..so that i pulls
The website is on the slave, not on the master
C
I mean not anymore, I killed it again
I didn't check the slave server yet
i am only looking at the master server
The repo updated normally on the slave server Tony
You are panicking for no reason
How about this
i will make this really easy
Instead of using a script to push and pull
I make a simple shell script titled "server-update"
and what it will do is it will just tell all of the slaves to update
From the github repo
C
How about that?
I am not sure..
Its okay
Go onto the master
and run
server-update
C
server-update hanuman
okay
it's working now
C
There, super easy
I mean I git pull.. its updating it
C
You see there is nothing to worry about
server is not working
webserver
http://206.189.85.199/
Dont use port 9999
just type into your URL
206.189.85.199

Screenshot from 2019-11-11 22-03-13.png
Screenshot from 2019-11-11 22-03-13.png
This is from the slave server
when you do
C
server-update hanuman
are you sure server-update works?
It triggers a pull on the slave
Yes, I am looking at the slave right now
server-update [repo name]
if you do server-update oscar-eggs
it will pull oscar-eggs from your repo
We could include the same kind of functionality in the master
C
So even the master gets updated
the title has been chaged to Tony on Nov1112

GOMCAM 20191112_0605460090.png
GOMCAM 20191112_0605460090.png
okay
but check if any changes in the master server is reflected in the slave
C
Slave pulls from github, so only if the changes are pushed to github, to your repo, will the changes reflect after server-update
I will check.. I guess needs more testing and examination
good job
sorry ..for the pitch.. i made

Screenshot from 2019-11-11 22-11-49.png
Screenshot from 2019-11-11 22-11-49.png
TonyBB test
Is what it says
C
From the last github commit
and thank you.. I need to read your documenation... please have some time to do that
The problem is that we are using flask to run a web server but we have not configured it at all
C
It was serving Index.html and nothing else
it was before.. the last one is Tony on Nov1112
C
I guess it still didn't reflect on github
this is a react app.. when I push it they will recreate ... anyway.. this can wait I will use a simpler web page
can I have documentation soon? before I go to work?
Bottom line is, changes are reflected. We shouldn't use the slave server to serve web-pages anyways
Just for updates
C
This is just for testing
i got it
here is how you use it
C
Let me just clean up the page hosting thing
please not here
C
and leave the update functionality
it will be lost
a file would be wonderful
Okay.
I removed the web server functionality for now
C
We can always use a real web server to host the pages
i will call it a night.. and go to bed
C
and not the experimental flask server
for an hour or so
C
Sure. You will have the docs by tomorrow
come on..
i need a basic logic
to talk about .. and some file location
where your codes are
please
Okay, dude
I will document all of it
Cut me some slack, I have been sitting here for lie 50 hours
Let me smoke a cigarette and I will write that doc

Documentation.txt
There you go
Everything is explained in there
Every command I added to the server and every program that runs on the slave
It even tells you how to serve a page, if you want to test it
I just checked your github repository
It still says TonyBB on the media.html page
So I don't know what was up
But, alas, everything works, and it works well
I hope the documentation helps. Every script I wrote and every functionality is documented there
Feel free to check out the code of those files too
I need to go sleep, so talk to you later
C
Have a nice night
I have enter this command on manster
server-update hanuman
on the slave server
cd to Slave
source Slave/bin/activate
to enable the virtual env
cd Slave
python3 slave.py
it says server may be overloaded or there is an error in the application
File "slave.py", line 23, in default
return("Cannot serve " + str(sys.argv[1]))
IndexError: list index out of range
I did the option too as you asked. but didn't work
python3 slave.py /root/repos/hanuman/index.html
12 NOV 2019 · 12:51 PM
when you see this. please check it out and try to fix it ..
i may be not available to talk to
I tested.. but when running server-update repo, the slave is not updating.. it's the same file
inside the target folder(repo name) there is no file.. just an empty folder
the remote hasn't changed.. so what does this mean?
it should have been updated with the chages.
You dont't cd into Slave and THEN activate Slave/bin/activate
Now it is asking me for your github account username and password
What did you do and why did you do it?
Nevermind
It is working fine on my part, so you didn't follow the steps
As they are

Screenshot from 2019-11-12 10-08-18.png
Screenshot from 2019-11-12 10-08-18.png

Screenshot from 2019-11-12 10-08-37.png
Screenshot from 2019-11-12 10-08-37.png

Screenshot from 2019-11-12 10-08-29.png
Screenshot from 2019-11-12 10-08-29.png
Of course you need to start the slave first, before master can ping it. And of course you cannot cd into Slave and then activate Slave/bin/activate. That is not how relative paths work
But nevermind. I am going to work on the slave now and change the API so it is more dynamic
The only change you are going to notice is a security one. It now runs on port 9999 instead of 80
So you need to connect to
C
[IP]:9999
hey
Can you stop hopping chats
Do you want to keep the slave running on port 9999
C
And to serve index.html from ~/repos/hanuman/
okay.. let's chat here
C
source slave/bin/activate
cd slave
python3 slave.py ~/repos/hanuman/index.html
then on master
server-update hanuman
okay... I will check
good job~~~
the logic wins over any other breakthroughs
One thing to note: slave-activate is not in /bin anymore, but instead in
~/slave/scripts
for security reasons
Also, you can put any bash script you want into slave-activate
C
and the slave will trigger it upon a get request
okay..
It is a security nightmare
C
Of course
can you update the doc too?
C
But that is the most I can do in half a day
I need more details on... how you connected both servers
Everything is in the docs, you just didn't read it
C
Properly
you run a script on master .. how does it get through to the slave server?
C
For example, logically, you cannot tell the slave to update if the slave is not running, etc.
i read it and read the code..
That is also in the docs
C
It goes through via GET request
curl does that?
where is the code for server-update?
done > curl.... part
also.. slave.py has a line list and string with [1], which I believe calls for a file.
C

Documentation.txt
i got error about it
Yes, curl does that
Yes, it calls a file, but it catches an error if there is no file
So it will happily serve even if the file is not there
C
Serve the update method, that is
so i am guessing the error with an empty folder... is something to do with github.com/aiegoo???
because the one I used to server-update is some other account?
C
Yeah, I added a safeguard for that. You can't run server-update with no arguments now
can you have it included.. so that we can specify.. which github account is we are using..?
server-update hanuman will update hanuman on the slave
C
I did, if you read it
okay.. thanks.. you are a genius.
It says in nice big text that currently only github.com/aiegoo is available
For security purposes
C
In the docs
because it didn't run this morning. i had actually had time to study your code
I can add other accounts?
on the next line?
Of course. I can add a file that will have a list of accounts to pull from
But all in due time
That makes it secure, because the slave cannot pull from any repo
C
It can only pull from ones I tell it to
so for now, it wouldn't work
Nope
Only for aiegoo
C
If it worked for any repo, then that would be a nightmare
can I cange it?
C
Nothing would stop people from pulling from the Zoo repo, for example
change
Sure.

Go to slave server
cd slave/scripts
and in slave-activate
C
you will find the hardcoded repo it pulls from
okay... thanks
Just add the URL
like
https://github.com/aiegoo/
Repo name and .git
C
will be added by the slave
we will be discussing our real project for the next two or three days.
C
Sure
next line?
replace the existing line
Or wait
Dont touch anything
C
Il make it easy
https://github.com/aiegoo/
https://github.com/dimtrije/
like this?
No
C
Dont touch anything
okay.. i will talk to you later.. i gotta do some other business.
There
C
Now the script looks like this
okay
go on
#!/bin/bash

repository="https://github.com/aiegoo"

rm -rf "$HOME/repos/$1/"
git clone "$repository/$1.git" "$HOME/repos/$1"
just change the repository variable
C
to like
within **?
repository="https://github.com/dimitrije"
C
and it will attatch
okay
C
"/[reponame].git"
how about credentials?
C
Don't need them for clone
if I pull from some other accounts not registered with creds such as ssh or password
if it is a private repo
yes
C
It doesn't pull, it removes and clones, which is the same thing, just doesn't require credentials
okay
l will try it out
thanks .. talk to yo later
Sure
Have a good one
If you want to clone a private repo
You need to add credentials to the URL
so it is, again, just changing the repository variable
Instead of "https://github.com/aiegoo"

it would be:

"git clone https://aiegoo:[password]@github.com/aiegoo"
"https://aiegoo:[password]@github.com/aiegoo"
Sorry
So if you wanna clone a private repo, here is a template what the "repository" variable in slave-activate should look like
https://[username]:[password]@github.com/[username]"
Since slave calls slave-activate, we could also make slave-activate call a script to build/run an application after the application has been cloned
That is the nice part about this architecture. We can expand it however we want
Because it is just shell scripts
C
Much simpler than something like Jenkins which is Java... Good luck modifying that
okay.
can you add some script specifically calls for the AutoInstall script to run
Are you literally not listening to what I am saying?

The slave calls a script called slave-activate
You can put whatever you want in there
And it will trigger
Just take all of the text from AutoInstall, and put it into slave-activate
And BOOM, like a miracle, it will execute
I created a binary for the master server
in C#
For server-update
Instead of using bash, now you can use C#
Of course, it probably won't work on an old system such as CentOS 7
Since it is written in .NET Core
But on a newer system, it would work
There. I have no idea why you want it, but you got it.
Now, whenever you run server-update
The slave will run install.sh
Which means that it will just keep installing Conda over and over and over
Pointless, but that is what you wanted

Program.cs
C
Here is the server-update source code, so you can compile it using Mono or something
sorry I put the other chat thread to archive.. this would be our main chat box
regarding, more sophistication... to keep track of what's going on (log file), I will have more details how far or what I want to be included. For one thing
what actions that lead to the slave updates should be in the logs including any commits (no specific details) in the form of gui... so that one of our manager can review and manage.
let's keep this as a our next project.
where can I find the server-update shell script?
Also, back to what we discussed before, but not explored is a method on how to use git as an update tool...
what we created will empty the repo, in an install environment, it would be okay, but what if the repo is in Giga bytes, and we want a small portion of it updated.. how do we go about it?
this is what server-update's shell script?
#!/usr/bin/bash

conf_file="/etc/server-update/slavelist.txt"

while IFS= read -r line do echo "Updating slave on $line"; curl "$line/get/?repo=$1"

done < "$conf_file"
then where is it located? where should I put the Program.cs once built?
If you want a GUI, we will be rewriting everything in C# or Pyton. As you know, you can't exactly do GUI programming with Bash.

server-update shell script is in /usr/bin/

I have no idea how you go about doing it. It is not my job to think about that, but rather the developers on site.

When you build Program.cs, replace the original server-update script with it. It is the same thing, just built with C#
I can build you a GUI for server-update and compile it for Mono.

I was also planning on creating a custom server for the slave which will not rely on Flask or Python, but will, instead, be a binary executable that you can just dump on a server.
But, that takes time and funding, so better leave it for later, if what we have works well already.
Slave is finished
I have both the slave and the master re-written in C# in a form of a binary.
I have provided a README for them, as well as packaged them.
server-update is a console application and slave is an ASP.NET Core application
But they work a little bit differently than the prototypes we are currently using
And so I have provided a README file for you to check out.
Get back to me when you can. Because you are going to like this.
If you wanted something to present to your bosses, then I have just the thing for you.
An entire production-ready automation system that is both lightweight and easy to use. The whole thing is ~70mb.
C
And works pretty much the same way like the one we made yesterday, only faster, better and with more flexibility.
13 NOV 2019 · 5:03 PM
https://ci4.googleusercontent.com/proxy/qYa6_H461C21RR-qYIwSBcI7qqS9WSiFAN0DaF9sKsbdOZ5S3C-vrr7s_W7pzqFo7qGPHn6zXYPCgzf3sLpi6Csr9HA9gNV6rWRnwUrSjrNGKy8ubI-d=s0-d-e1-ft#https://ssl.gstatic.com/docs/doclist/images/icon_10_generic_list.png
errors same as yesterday
I have no idea what you just sent me
C
Now I am wondering: How is it that I get no errors when I use it, and you do?
Did u see it?
You sent me a small png of an icon
This is getting tiresome. You really should read the manual again.

Screenshot from 2019-11-13 09-42-23.png
Screenshot from 2019-11-13 09-42-23.png

Screenshot from 2019-11-13 09-43-10.png
Screenshot from 2019-11-13 09-43-10.png
C

Screenshot from 2019-11-13 09-42-27.png
Screenshot from 2019-11-13 09-42-27.png
https://drive.google.com/a/falsto.com/file/d/16nUyiEMNyuFOK52DTbIOMgOxNj84MT6R/view?usp=drivesdk
Where is the readme?
I sent it in the chat
Documentation.txt
C
Like 2 days ago
I read it
So what is the problem? How come it literally always works for me, and never for you?
And I am doing it on your servers.
C
So there is no reason for it not to work for you.
Lets find solution
Here is the solution
You start the slave and then exit the SSH session without running the slave in the background, so it exits as soon as you leave the SSH session.
C
Because it is bound to the terminal.
Howndo exit?
Solution: Run it in the background before you leave.
C
This is a prototype, not a production-ready application.
How do I exit ssh
By typing exit
Into the terminal.
C
How do you not know this?
Teamview pkz
Nah
C
There, now the slave is running in the background
Sysrem restart required
C
Not really
Nowninam root
C
Or restart it, if you want. I made the slave run in the background and exited the ssh terminal without a problem, so it will run forever now.
Address already in use
Because IT IS ALREADY RUNNING IN THE BACKGROUND
Do you even read what I am saying?
I started it in the background and exited SSH.
It is RUNNING
So the address will, logically, already be in use
C
Because it is in use by the slave, which I ran in the background.
Okay working
How aboutngit command?
You really need to learn how the command line works if you plan on using it. No offense.
Nothing about the git command. If you want to change it, go to ~/slave/scripts and you will find it there, slave-activate
I told you this ALSO
C
And it is like you just do not listen.
Okay
Onto the important part.
I have finished creating a production-ready version of our automation system. It is the same thing we have now, just more secure, faster and more flexible.

I wrote it in C# because you worked with it and it would be easier to read.
Now, what I can do is implement a catcher for webhooks on the master server.
C
So whenever github sends a request to it via a webhook, it can update AND tell all of the slaves to update as well.
I changed yearbto 2919
But its not updated
But all of it is standalone, and doesn't serve any web pages.
Dude, the current server only serves index.html
It doesn't serve media.html
Or the github repo hasn't updated yet.
I don't know, nor do I care.
I am trying to tell you about something here.
Something more important than Hanuman pages.
Are you even reading what I am saying? About the part where I created the whole automation solution for you from scratch? Or do you simply don't care?
I can expand the new solution with a catcher, that will catch the webhooks from github and then transmit that to all of the slave servers, so instead of you having only one server receiving the webhook, you can have an infinite amount
C
AND all of them can run custom bash scripts locally, to pull/test/build applications.
I am going home. Talk to u then
I appreciate it
All done.
I created a master and a slave. The master will catch github webhooks and then broadcast it to all of the slaves
Alternatively, you can use server-update to do it manually
Of course, that is not on your servers
I still have it here, freshly compiled
C
And working.
i got one thing to do...
Yes, do the thing in the wiki, right
C
And it is done. That is what I am telling you.
I'd like some logics added
by diving the slaves into groups
under different users
and instead of emptying the slave repos
to update them
C
No logics are gonna be added. It does exactly what the wiki says.

If you want to divide slaves into groups, and perhaps use a configuration file for different users, then you are pretty much asking me to build you Ansible.

And it already can update and not empty the repos, you just gotta tell it in the form of a bash script.
okay.. so grouping is going to be another project??
or can it be done by assign users with slavelist?
by giving each user a different list of slaves
Grouping is not going to be added. I already have a solution for you and that is called Ansible, if you want that sort of thing.

My automation solution catches webhooks and broadcasts them to a potentially infinite number of slaves which then do what they are told via bash scripts.
C
It is extremely simple, yet extremely efficient.
okay
C
If you want me to build you, basically, Ansible, then that is going to cost a lot more than what you are paying me.
let me figure out how to connect with github... it seems to have connecting with the remotes
what do you mean by that??? what involves in doing that? what role does the ansible play in it?
to have problems connection with the remote
If you want roles, groups, users, and all of that jazz, then that is going to require a lot of time and a lot of coding. It is not going to be painless.
C
And I am one person.
let's forget about it.
The kind of functionality that you are casually asking me to implement is something that a corporate-sized project can barely do with a whole team of developers.
C
For example: Ansible.
I am interested ..in Ansible.
why is that anything to do with Ansible?
Then use Ansible.

I created this application because it seemed fun to me, and it works, in 2 days worth of building.
I am using Ansible as an EXAMPLE to what you are asking me to do.
Basically asking me to, alone, implement a whole corporate-sized solution with users and groups and roles, etc. etc.

And I am telling you that, if you want that kind of functionality, it is not going to cost 50$, but rather something like 5000$
And I am using Ansible as an example, to tell you the type of application you are basically asking me to build.
So yes, you are basically interested in me making something in the scope of Ansible. And for 50$ that is just plain out not going to happen.
C
So no users, groups, policies, passwords, or any of that jazz.
that's what you are saying. I am just following my own research.
not because i am relying on you to build.. it's not going to happen then.
thanks for clearing it out to me
as you and I first started this as something to build.. not as a business proposal... even though it helped to present this idea to among my colleagues.
C
Well i built something that you can present
I have a question... i made a change to a file on the master server
C
And if you want to add additional logic, I made sure to make it super easy. Just add bash scripts
then I ran the server-update to have it cloned to the slave.
then why has this not bee reflected on the file on the slave repo
I have no idea. The slave does a fresh clone into the repository
Check the slave-activate bash script
Maybe the problem is there
You literally work with A.I, how are you not able to troubleshoot this by yourself?
All of the slave logic is in the slave-activate bash script in the scripts folder on the slave
C
How should I know what is in there
whre is the file located?
slave-activate
...
Amazing
I literally just told you
And you are asking me
slave server
slave folder
C
scripts folder
scripts
i got it
you changed it to script
Then change it back, I dont know
C
Or leave it if you know where it is
I need the install.sh... to stop running all the time
each time i ran the server-update.. it will run.. so
You wanted that. I told you that it is pointless. If you want to stop running it, modify the slave-activate script
C
It is literally a 5 line bash script, Tony. You cannot tell me that it is too difficult for you to modify it.
i got it under control
C
The project I finished right now in C# is a bit more sophisticated
i don't have time to do this.. i got a test coming up november 23.. it's way more important, even more than going to work
okay
C
Tony, you do realize that I cannot wait around for you to tell me that there is an error and to immediately go fix it.

I made the application super easy to understand and work with so YOU can fix it.
i am struggling with connecting with github
It is not automation if you have to call me every 5 minutes to tell me that "it just ain't workin' "
C
Without even looking at it
i don't understadn as i changed and updted ssk key
still it keep asking me user name and password
C
I don't know about that. That is all on you.
i enter them correct.. but it says invalid and authentifcation failed
on other servers. and on my three pcs. work just fine
I have no idea
I didn't touch your git or your github
C
So it is beyond me
I am just at a loss, that's what. not your fault
maybe it's chmod?
i may need to change the chmod to .ssh key?
how do i do that?
only the id_rsa.pub
i shouldn't chmod 755 to .ssh
only the public key
not working
C
Not really, you don't execute those keys, it just reads them
i got the solution
then can we have more than just one address to start the webserver?
it seems no terminal is running the webserver.
but
I got the error saying address already in use
Oh i remember.. you said.. it will run forever
says couldnot update tin-dog
how come????
you gotta help me out here
why server-update is not working
it's simple as taht
You copied the script and now it is running the wrong one
When I do server-update tin-dog it works
check ~/repos
on the slave
Tony, you got to learn some basic troubleshooting
Your new script was slave-activate~ which is not the same as slave-activate
C
I know Linux has been made easy-to-use over the last decade, but it is not THAT easy to use.
can u check?
I did. It works. It successfully cloned the tin-dog repo.
Check it on the slave.
C
Read what I write, don't just repeat "Can u check?:
okidokie
What are we going to do about the thing i made in C#, which is just a good version of what we have
C
?
okay
i just wish things are not this particular
C
It is a prototype. What do you expect?
you gotta pay attention to user experience... too
good program should be intuitive
C
It's a prototype, Tony... A hacked up application for testing the concept.
no argument over that..
i told you many times, you are a genius
C
If you want something easier, then I have that for you too
so leave it at that.. and let me check if I can make it work this time
what do you mean?
how do you make it easy?
C
Well we don't need the prototype anymore, since I finished the solution that I was writing in C#
great.. thanks
It is literally what I am telling you about the whole day
And you aren't listening.
C
What I said was, I have the solution for you that you can present to your team right now.
are you going to install it?
ohh.
it will be next Tuesday..
I am not going to do anything. I wrote it. Il give you the source code and the binaries and you can work on it until Tuesday.
C
I tested it and it works
okay
C
You and your team deploy it
great... thank you so much
C
No problem. I mostly did it for fun
Well so much better, if you had a fun
C
It can do everything the current prototype is doing, only this one can catch github webhooks from push requests and is faster, more flexible and easier to manage
where can I find log file of my commands?
.bash_history?
C
cat ~/.bash_history
[root@dimitr bin]# server-update tin-dog
Sending request to http://206.189.85.199:9999
Could not update tin-dog
i want to look at the log file of this
in other system,, i would enter; rasterisk gvvvvvvvvvvvv
it will print out the logs in real time
I just tested it from my own machine

Screenshot from 2019-11-13 14-41-53.png
Screenshot from 2019-11-13 14-41-53.png
C
Literally what is the problem?
we are accessing same server from different terminal
it should be the same result
try it manually
curl 'http://206.189.85.199:9999/get/?repo=tin-dog'
C
Literally from anywhere
semi colon is requried?
No
C
leave it out
okay it works
but the browser shot out internal server error
Maybe hanuman repo is missing for some reason
I don't know
C
I cannot solve errors every 3 seconds
it's one page index file
not like a hanumna..
tin-dog.. is a single-page app with html and csss
C
Tony. Listen to me. Every 3 seconds you report an error.

I told you it is a prototype. It does not serve anything other than hanuman. It does not serve tin-dog, it is not a WEB SERVER like Apache, it is not an application meant to serve web pages, it does not do ANY of it because it is a PROTOTYPE.
Failed to load resource: the server responded with a status of 500 (INTERNAL SERVER ERROR)
okay
If you want to serve tin-dog then go to the slave
Kill it
run it again
with
C
python3 slave.py [path to new file to serve]
exit will kill it?
then run python ... command?
It is a prototype, and serving web pages is not even going to be an option because it is not meant to do that. An automation application is not supposed to, nor will it, serve web pages.
C
We are making an automation application, not an automation application which can serve web pages, do dynamic rendering, making you coffee, singing you a song, etc.
it says Address already in use
C
It is meant to run stuff on the slave server. That.Is.It.
okie
Tony. Kill it
netstat -tulpn
see which pid is using 9999
then do
kill -9 [pid]
TO run it in the background, do
nohup python3 slave.py [path to page you wanna serve] &
then exit
I told you this like 100 times already
C
Pay attention!
kill -9 30961
what does the nohup do?
disowns the process from the current session
and & moves it to the background
So when you exit, it doesn't stop the slave from running
man nohup
C
Read the manual
okay
it's working
nice...
do you work?
I am sorry, and this sounds personal
I want to get to know you better
Why?
Okay, I will cut you some slack
This is my job
I do freelance programming and system/network administration for a living
And that is pretty much that.
I used to teach and worked as a writer, but I got bored of that a while ago. Now I work as a dev/ops freelancer full time.
C
But I think the only thing you absolutely need to know about me is that, whatever I do, I do it really well
if you are doing this for a living, I think you can do better if you become an alter ego for someone with a better opportunity.
???
C
What does that even mean?
it would be a game changer if you find the right person.. I believe what you can find within a 5 minute span would be just your own knowledge, like from your own head.
Of course right things can happen if you find the right people
C
But I am still not sure what you are getting at.
that's as simple as that. you don't want to work as in a regular job, but you can find someone who likes to do and get paid a lot more... you become his alter ego. of course. It has to have some sort of trust issue.
C
It is not that I would not want to work a regular job, because I would. I just can't because I don't have the qualifications and no company would hire me, even though I have the skills necessary
that's what I mean
you want to try that out to see if it really gets through.on a trial basis?
I don't know what that entails, but sure.

Maybe you can tell me what you have in mind.
C
Do you want me to work for you, and with that, indirectly, for your company, or....?
you got it
but I need a lot better position than what I do at the company
C
So how is that different from me working for you as a freelancer? I already work for you.
freelancing is not same as you become my alter ego, vice versa
can I have your specs ... not just a way to advertise yourself but a more serious details what you can do and a category you would put in a job market?
you said devOps.. but it's just too broad. imagine in a position of your employer.. who are always on a lookout to find a talent.
what can you do for him?
I will make about twice as much I will make if I have your knowledge
right now i am a researcher.
but devOps?? here in korea would fetch twice as I make
You want to know exactly what I know and do?
I mostly do system and network administration, but have also taught myself to program.

I know how to fix and maintain Windows, Linux, BSD and UNIX systems. I use C# and Python, but I also know Ruby, C/C++, various dialects of LISP, and many more. Of course, knowing programming languages doesn't mean anything by itself. But, for me it does.

Because I also work with electronics.

Some of notable projects include translating books using A.I,

creating a program that can decrypt itself and then run itself from memory, implementing both static and dynamic evasion techniques,

creating my own Linux OS for personal uses,

creating a Linux OS for cloud use , implementing a kiosk-server model,

etc.
But, If you were to sum up what I do, it would have to be
Systems/Network Architect and Administrator
And, not to mention, helping you create your very own automation solution, which I achieved in creating in just 2 days worth of thinking/programming
Mostly thinking
But, as it stands, lets say that I am a system/network administrator
The Ops side of Dev/Ops
Even though I can also do the Dev part extremely well
My only problem is that I am self-taught in literally everything that I know, and, because of that, no company would hire me. Even if the stats show that, alone, am worth as much as 10 average programmers combined.
So that is what I do.
I know programmers and admins much worse than me who have jobs because they have certifications/degrees. Even though what I do they couldn't even do in their dreams.
But that is besides the point. I am not looking to compare myself to or compete against other people. I just do my job and I do it well.
And that is what I do.
What I can do for my employers is manage all of the systems and solve systems/network related problems extremely fast which means almost no downtime.

I am also a trustworthy person when push comes to shove. And this kind of work requires a lot of trust, because an administrator can literally do anything.

If you hire just anyone as an administrator, you might as well just roll the dice and see if you lose your entire enterprise by chance.
My work ethic, on the other hand, is extremely well grounded. I am as transparent as possible, so you do not need to "roll the dice" when working with me.
C
I hope that gives you a clearer understanding of how I do things.
Okay. let's talk some. I fell asleep.
s your skill sets are among others
Windows, Linux, BSD and UNIX systems. I use C# and Python, Ruby, C/C++, various dialects of LISP
in a nutshell; system/network architect /adiministrator
I said I use C# and Python, but I know other languages, which I don't particularly use because Python and C# can handle pretty much everything I need
C
Yep
how do you keep your work?
C
What do you mean?
I mean .. is there a repo or your local pc?
C
Like, how do I keep all the applications I make?
yes
C
Nah, I have Freelancer folder with all of my employers and I just categorize projets there
do you have experience with Cisco"s sandbox?
C
I mostly wipe everything when I upgrade my system
here on the freelancer.com?
C
No, on my computer
okay
Just like I have a folder for Python and a folder for C# projects
C
Things I write do not mandate the use of repositories, and I am not particularly attatched to my code
can you.. at least put your python and C# project relating the best of your work?
C
I can tell you exactly what I did and how I did it, but I don't keep any of my code or any of my projects once I don't need them anymore
how can I show or demonstrate your work?
I am not a programmer, so I don't particularly care about people admiring my code
C
But if you wanna show off my code
its not you
C
I have the Spire application I made for you
I am
what is Spire?
The automation system I built for you in 1 day
That I talked about
The thing we prototyped with Bash and Python
Yesterday
C
Which is now finished and re-written in C# from scratch
I need you to write down some of your work.. then in words... and it would be better if I can demonstrate.
C
That is gonna be hard to do, because I don't have any of my work on my machine. If you want it in words, I can do that.
okay
can you script ... like have your machine learn and recognize a voice?
so example, you can transcribe according to a talker?
You can hardly demonstrate my work... unless you know how to build a Linux distribution and/or do static and dynamic evasion using AES256 encryption
C
Sure. A.I can be made to listen and recognize voices
i can let you run your own linux droplet
C
But we are getting into the programming waters. And i told you that I am not that much of a programmer.
also.. there is a process called speech to text in google and amazon
they provide transcribe service...
I know
But you can make your own A.I do that
C
Although it is fairly easy to just use Googles A.I
i want a program to utilize their services.. so that we can produce minutes from a conference or presentation in a live form... or at least like 5 minute delayed
See, Tony, I am more of a "whatever does the job" kind of person. I don't particularly care about this or that technology or solution or this or that implementation. I just care about things that get the job done the best
I can make that
C
How much time do I have?
there is no timeline or deadline for this...
C
Alright. But keep in mind that I still need to work in order to make money, so it will take a while, since I will be doing it in my spare time.
but I can switch my job.. with that.. I make about 27 dundred... but I can go for 4000usd and anything more than 2.7hundred we split in half
C
For now, I have a present for you, which you can present to your team and see what they think. This is bare-bones and everything can be added, but it works, and it works well.
I wasn't targeting for a income or paychek until now
C
Just let it upload
but if I have another mouth to feed.. i can be a little greedy too
oaky
go ahead
C
I am not greedy, I am actually not that demanding at all. But I am not working for free.
okay. that's the idea.. who knows.. if things are right... we can have a side project going all ways
C
Sure. In the meantime, since you work in Unity, you must know some C#
we can talk about his more later and now on
C
You can tell your team that you built the Spire
let me hear what you got
It is uploading.
Tell your team you built the Spire and that it can help your company handle automation easier. If you have developers, they can also work on it and you can create your own software solution for automation, which you can either sell or just use in-house
Show them the README I left in the .zip file

Spire.zip
C
It is not complicated and it is not big. By Tuesday, you can get a grip on what it does and how it does it
can you attach the readme file here
C
Everything is in the .zip
okay
Source, binaries, README
everything
If you do manage to convince your team to adopt it, maybe you can give me a little gift in return
Helps both ways
Although be careful, since the files are signed with my name
C
It helps build trust
so you want me to present your work to my team.. what is the benefit of this cover?
unless i tell them all the work I presented to them is bogus
C
You said you could present that work to your team. I am not asking you to do that, nor demanding anything. I build the Spire for you to use, and you can use it however you want.

But you COULD learn how to use it and how it works and present it, and, who knows, maybe it gets adopted and worked on further
our company would need this kind of solution
as their list keeps growing.
list of servers attached to terminals...
C
The architecture is good, the software is good, and it already works. If you need this kind of solution, then learn how this works, learn to read and understand C# and then present the Spire as a possible solution that you worked on and could maybe get the whole team to work on
terminals in thousands.. I don't know the number.. exactly.. we are presenting our solution to a client who maintains 2000 terminals in a city area... where they want deploy our work
For it to work you just need to extract a single folder onto the server and add the server IP to the slavelist... you could manage thousands of servers via a single command
Since all slaves do is run bash scripts confined to the scripts folder
You can have however many scripts you want and run them all via a single command
On all of the slaves
By broadcasting the script name to all of the slaves from the master
Using the server-update command
It is basic, but it works, and there is no limit to how many servers it can cover
I even made it multi-threaded and async so it is extremely fast
And it will NEVER crash
Unless the server itself crashes
The idea is like this:

Master runs server-update [script name] -> slaves receive the script name -> slaves look for the script name in the "scripts" folder -> if they find it, they run it, otherwise they throw an exception
So all of the logic is within the bash scripts
It is essentially a system that you can use to broadcast a command over an undefined number of hosts
AND it can catch web-hooks from github
And then broadcast i
it*
C
So it basically does everything that you wanted, and more
for me to be your alter ego.. you gotta remove any trace of anyone other than me
?
If you want to do that, then you have to compile the code yourself
So it would be signed and stamped by your OS
C
And the source code is there, so you can do it
so it's compiling .. that is signed with?
okay
Both are ASP.NET Core projects running on .NET Core
C
So no Mono
how do I do that on my local machine?
Every file is timestamped and has metadata regarding its creation , author, etc.
C
You need .NET Core installed and also dotnet-warp
please give me a link to it
C
You figure that on your own. Use Google, it is not difficult
okay
You need to use ASP.NET Core to compile Master and Slave servers, and you can compile server-update using standard dotnet core
You already have binaries in the zip file, so you don't need to do anything really, because I already compiled them
But, they are signed by my machine, so if you are paranoid...
I hope you realize that I cannot do everything myself here
Because if I do, there is a chance that you won't be able to follow along and if someone asks what this or that is or how it works, you wouldn't know
So I am giving you the base and you try and jury-rig the rest
So that you can handle it
An idea, a starting point and directions
C
You know what to do next.
okay.. i will do
C
Let me know how it goes. Maybe, just maybe, this works out and we end up working together for a longer time
hhhh... i told you i got a test coming up on next Saturday.
I tried to push lab work until Friday... but right now Tuesday. I will try but it would consume all of my free time.
I will try, though
It is a week of your time that you are trading for an opportunity for a brighter future
Who knows, maybe they assign you as the creative director for the project
Maybe they really like it
C
You are gambling a week of your time on a chance to succeed
can my laptop handle the compiling job?
C
Mine can, and it is not that powerful
okay..
Learn how to install and use .NET Core
There is a package for it on every distribution
It is not that difficult
I used a tool called
dotnet-warp to create the executables
C
And you should too
okay
C
Talk to you later then. And good luck. Let me know how it goes
https://www.nuget.org/packages/dotnet-warp/
C
Yep
got it.. good night
C
And if you are on Windows, installing .NET Core should be a breeze
okay
14 NOV 2019 · 7:01 PM
Hey Tony, I wanted to ask you something
You told me that your boss knows about me and that I might get hired on company expense
What happened to that?
C
Is that still a thing?
Are u planning to migrate to Korea?
Hey i am on a train going home
C
I am not planning to migrate to Korea XD I can always work remotely, it is not uncommon
I want use a playbook using ansible too.
Can u create one?
Today, no
Besides, I have no idea what the network looks like
C
I can't create a playbook on random
Okay. Have a great day.
C
Don't you know Ansible? Why can't you create a playbook? You know what you are dealing with
15 NOV 2019 · 5:37 PM
I have opened aws instance.
ec2 and I will check if i can make two slave servers now
15 NOV 2019 · 10:25 PM
HEY
106.251.252.2
is that you?
i am going to block this ip... if it's you let me know.
i found out it was from my new amazon server
16 NOV 2019 · 6:26 AM
Now, what I can do is implement a catcher for webhooks on the master server.
User Avatar
So whenever github sends a request to it via a webhook, it can update AND tell all of the slaves to update as well.
is that working? In the webhook, I need to setup a payload url and secret, what should I enter there?
16 NOV 2019 · 8:15 PM
C
I don't know, Tony, I told you to look at and try to understand the code and modify it if you need to, I really don't know what else to tell you.
okie
C
The code is bare but it works. If you need to add features, then you are going to have to do it yourself
tell me, in the github's webhook payload url, do i enter anythingelse except the base url?
i mean the payload url in github and the handler in your code has to have something connected.
You have to target the server, so URL + port, which is 8000 for the master
It will receive the JSON object from a push request
Extract the repository name and broadcast it to all of the slaves
Or you can use it manually with server-update
C
It is all in the manual
17 NOV 2019 · 12:54 AM
in the github manual, it specified ip/git-hook/ so I guess this is an example... iso it is the master ip:8000.
it didn't get through to me how this webhook works.
Plz bear with me.. what I read in your manual is just basis and I am struggling to act on it.
so how about this?
if you have time.. make a list of all the commands with variables...that I can use in terms of operation... I will pay you for that..
plus.. i need you to help me with setting up amazon server
with this master and slave settings... because I want to delete the slave server with digital ocean
I did enter https://159.89.192.225:8000 in the payload url, but it fails with a Failure when receiving data from the peer
there is a log wit lots of info (json)
"updated_at": "2019-11-16T16:08:41Z",
"created_at": "2019-11-16T16:08:41Z",
"url": "https://api.github.com/repos/aiegoo/ansible/hooks/158343606",
"test_url": "https://api.github.com/repos/aiegoo/ansible/hooks/158343606/test",
"ping_url": "https://api.github.com/repos/aiegoo/ansible/hooks/158343606/pings",
"last_response": {
"code": null,
"status": "unused",
"message": null
}
https://github.com/%5Bowner%5D/%5Brepository%5D/settings/hooks">https://github.com/[owner]/[repository]/settings/hooks
here's the webhook sample

webhookSample.png
webhookSample.png
17 NOV 2019 · 7:29 PM
Tony, I told you that I tested it by throwing an example JSON request at it, as specified by Github.

I took the example JSON object that Github said they send upon a push request and threw it at the master server and it worked.

I also told you that you should get familiar with the program and how it works. And, I don't think I am asking much because complete code is ~50 lines.
And seeing how much of the code is throwaway C# code for class and namespace definitions, the complete code is barely something over 30 lines.
Now, if understanding 30 simple lines of code is causing you great trouble, how do you expect to be my alter-ego?
C
See, this is what I was aiming at when I asked you how this would work: The money would be great for both of us, but how do you suppose you would be able to tag along, if this simple of a project is causing you this much trouble?
hey. simpler would be just giving me the fix I need. what got wrong?
Nothing, at least not on my end. The master receives a JSON object through a POST request from Github. I took one of their example JSON objects and posted it to the master, and it worked.

server-update and Slave work as intended and have worked as intended from the get-go
C
And you don't need to point the webhook to master/git-hook, but rather just the master server on port 8000. There is no git-hook subdomain on that ASP controller, so it is just going to throw a 404 at you
what happened to the json object I triggered to be sent to the server?
okay
It was supposed to be received on the master via a POST request.
But ASP is different. It uses a MVC model
If you point it to [ip]:[port]/git-hook, it won't work because there is no "git-hook" subdomain.
The master throws a 404 on GET request and receives only a JSON object on POST request
Everything else gets dropped
And the reason for that is that it serves as a web-server, but it does not actually serve anything, as in, for example, web pages.
C
Needless to say, you are free to modify the code however you want, if you don't like my way of doing things.
git_hook.php or some file.. to handle the request
this won't work..
how don't you see a problem and leave at that means nothing on my end is going to work
then even your ingenious codes are going to waste in a filder
folder
What part of this do you not understand? You don't need a file to handle your requests, it is just how PHP works, and PHP has literally no connections to ASP.

PHP uses individual files to handle different URL-s, and it is not how an MVC framework like ASP works. All requests on the ASP are handled by the Controller class which then routes responses based on requests.
C
For all I care, you can ditch the whole project I did and just copy-paste the PHP example.
dear... it's nothing to do with my understanding.. I need it to work.
i set up a git webhook, but it doensn't work.. that's all matters.
C
If you want to use PHP because it tells you that "You need a file"
I removed it .. but it didn't work
i used originally only the my ip address
C
Again we get into a situation of it working for me, and not working for you... Like literally every other time. And then I come along on your machine and magically it works again.
I gave you the screen shot,... that should explain. but it didn't
C
You gave me a screenshot of an example which I already read. And the only reason they mention "that you need a file" is because the example uses PHP.
do not beat around the bush, either I am stupid and get it working.. or somehow it does have a glitch or a missing piece
C
There is no missing piece. If there was a missing piece, it wouldn't even run, or load, for that matter. Lets not talk about the fact that it wouldn't even run for testing.
here you go

GOMCAM 20191117_2137280024.png
GOMCAM 20191117_2137280024.png
i gave you the a piece from the log output, which says there's no peer connection
there is a log wit lots of info (json)
"updated_at": "2019-11-16T16:08:41Z",
"created_at": "2019-11-16T16:08:41Z",
"url": "https://api.github.com/repos/aiegoo/ansible/hooks/158343606",
"test_url": "https://api.github.com/repos/aiegoo/ansible/hooks/158343606/test",
"ping_url": "https://api.github.com/repos/aiegoo/ansible/hooks/158343606/pings",
"last_response": {
"code": null,
"status": "unused",
"message": null
}
I don't know. I don't have GitHub so I can't debug GitHub.
C
If you aren't satisfied with my application, then do not use it, or use the one given in the example.

Or you can use server-update instead of the master server to manually control the slaves.
you know what, it's supposed to work.. then evade it.
do not
It does work. Same way the Python prototype worked, but you said it does not and then it took you a week to realize how to use it.
C
After I told you how it works like 30 times.
I told you I didn't have time to test or use it.
you sound like someone who wants nothing to do with this.
i told you from the beginning that webhook should be used.. and you kept saying you knew how to bypass the webhook entirely..
i told you there are parts that need to be worked on... for example, instead of emptying the slave repo, to be able to update..
C
Because I am. I worked for you, for relatively low pay, because you said that there might be a chance that your company hires me on company budget.

Then you offered me that obscure alter-ego thing, which would never work because you cannot fake knowing how programming and dev/ops work.

We did bypass webhooks with the server-update program which updates the slaves.

I don't have GitHub, so I can't test the master program, outside of chucking JSON at it, which works.

Your last complaint is with the updates, which do happen, because the program freshly clones the repo. I told you, I think 30 times now, that if you do not like how it works, you should just change it. It is a 2 line bash program, so it should not have been difficult to do that, but I guess even that is asking too much.
freshly cloning is not like updating it. it's entirely different. Freshly cloning means it pulls everything anew instead of updating the changes.
only the changes.
as i said, you are focusing on other stuffs than the issues at hand.
C
Im done. From all I have done and tested, everything works. If you want to update this way and not that way, then be my guest and modify the 2 line bash script that is used for slave logic.
also, i told you many times, when I make changes to the contents of a repo, later when saved in the form of commit...for which I wasn't able to push to a remote repo nor to reflect the changes in the slave
C
The best part is where I told you that like a million times and yet you are still baffled by what I am asking you to do.

Just like with this program I made with C#. It is like my words are just flying over your head when I say that you should test it using GitHub, it is like I told you to do God knows what.
I am testing using Github
I see problems then and still got the problem... why don't you open a github account or take back what you already have.. see it for yourself
C
So, if it does not work, then modify it. I told you that you will need to do that, and you said "okay", and I said that like 5 times, just to make sure you understood it, but I guess that is not the case
it took me all day... testing your app, trying to fix it or see if I am missing something.
how can I modify?
C
You add code to it? Or remove code from it?
i can add what the program can process, but you are supposed to make the program to work
C
I am not going to open a GitHub account that I never plan on using.
nope..
you can use gitLab
gitbucket
whatever
it's just the same
C
No it's not, because the API is different. And besides, the program works, and if it cannot process something, that means that the incoming data is incompatible, which is literally what you said just now is your job to handle.
can you believe how ridiculous it sounds? you built something you can't debug, because you never plan to use it
json objects are just the same
either coming from Github or gitBucket
C
I followed the guidelines that GitHub themselves say the request looks like, and I threw the request at the master, just like they said it should look like. It is literally the only kind of testing I can do from here.
so testing it from my end of line is to use the actual github webhook
C
It is not ridiculous. It is like my friend making a Facebook game, even though he does not have Facebook... Because there are official guidelines on how to do it.
and it didn't get through. as the log says.
C
Yes, thank you for actually getting it...Yes, testing it from your end of the line is to actually use GitHub webhooks.
I told you .. i got a board test coming next Saturday... I need to study for it. but instead testing this all day long, and you are not helping me
instead of chatting nonsense for hours, I want you to find a solution
I told you that you are going to have to test it yourself. You said "Okay". I told you that you should change it if it is not quite right. You said "Okay". I told you that I wrote it in C# and that you can choose to not use it. You said "Okay". And many other things, big and small, I mentioned, and you said "Okay".

Now you are asking me, again, why I don't just giddy up and jump to your aid as soon as you yell "Wolf!" like you did every day with the Python prototype.
Complaining that it does not work, and this and that, and every time, for like 30 times, I told you, showed you, literally sent you pictures and manuals of how it works, and you were still baffled.
C
I am not doing this anymore.
if you say so. what can I do?
Literally what I have been telling you the entire day.
Modify it however you want. That is literally the reason I sent you the source code, so that you can do that.
C
Because I am done.
so I am back with a feedback.
you are backing off, or checking out.. how wonderful!!!
server-update is not working
it should have said successful.. now it displays request ip....

GOMCAM 20191118_0308150212.png
GOMCAM 20191118_0308150212.png
18 NOV 2019 · 5:10 PM
did you check anything?
No
C
Because you do not bother on your end, but instead bother me. I know that it doesn't display "Success!". It is because I made it that way, and if you took a second of your time to actually look at the code, you would see that it doesn't print out the response it gets.

I put that there just to see if you would even take a look at the code before complaining, and you didn't.

So if you don't want to take a literal second of your time to bother, why should I take hours?
Thats not true.
I told u i spent all day long. Thats why i got what i got
But as i said, its up to u whether to believe it or not
19 NOV 2019 · 5:50 PM
hi, I have added some files to my ansible git repo, where you can find some process we are handling at the time of adding new terminals (including a pcs) in our company. See if you can pitch in as the files needs more work.
21 NOV 2019 · 10:33 PM
hello
good to see you again
haha
nice to chat with me?
I skipped my work today...trying to figure out how to run playbook from my master to slaves
C
https://github.com/DeeDee-CX330/Spire
cool
good job
It is extensible. You can build your software around it, because I designed it so well. I even added logging, and safeguards.
So no need to use Ansible anymore, if you don't want to.
I implemented low-cost encryption on it, so it is as safe as SSL/SSH
Dare I say it is even better than Ansible
C
The only problem you have now is that my program is public, so you can't say you built it.
no problem.. i didn't mean to make capital on it anyway
i told my colleagues we should do the same except for the company... as we work for them
Now you can fork my project. It is a finished product and is also free to use
I haven't forgotten about you
Don't worry
I was just busy enough to where I couldn't work on your projects
As you can see
No, Tony, you work for them, I don't
That is the key difference
C
But now, I actually could... indirectly
22 NOV 2019 · 5:46 PM
hi
23 NOV 2019 · 4:25 AM
Yo
C
Whats up?
I got the test today
Ummm.... Okay
Got good news for you... I plan on adding YAML support to Spire over the weekend, so you can group IP-s and update individual groups
At that point, Spire will be production-ready
So far I have added extensive logging, low-cost encryption and a bunch of other stuff... You can still use it, although I would hold off on doing big things until I add full YAML support for the slave list
But after I do, you can pretty much ditch Ansible
C
If you want
23 NOV 2019 · 6:08 PM
hey. that's a lot of work. I will see if I can keep up. Why are you dissing Ansible? I like python in general.. it's very verbose and a great learning tool
With Ansible, all of the logic is done via Python.

With my tool, you can code the logic using literally anything.
It is, by nature, easier, faster and smaller by nature, and is more flexible and dynamic than Ansible.
I can make a C# program, compile it and then make the slave run in, if I so desire.
Ansible uses SSH, my tool uses a form of encryption which comes at a much lower cost and doesn't require you to fiddle with keys and passwords
There are so many other benefits
You basically have a secrets file whose contents get hashed along with the filename you want to run.

The only thing you need to do regarding keys and such is have the same content in the secrets file on both the master and the server, so that one can encrypt/decrypt what the other one is sending.
The time it takes for Ansible to even connect to a host, both the master and slave can hash, run and return.
C
Not to mention that my tool runs fully async.
Say, is there a better way of accessibility to a customer u provide sevice to than ssh?
You lost me there
Or vpn?
What are you talking about?

I am talking about encryption and the cost you gotta pay to have it.
VPN or customer accessibility has nothing to do with it
But if you are asking if it is easier to use my tool than to use SSH, then yes
I literally have no idea what you are talking about when talking about VPN-s in this case.
But sure, you can route the master commands through VPN. The slave does not care, as long as the secrets file is the same on both the slave and the master
If you don't know what symmetric encryption is or if you are confused by the source code on my GitHub, then please ask someone who knows that kind of stuff to take a look at it.
I am not here to teach you computer science
I am not talking about customer accessibility or customer service, I am talking about security and overhead that comes with encryption.
C
If you don't know what all of that means, then ask someone who does.
24 NOV 2019 · 7:06 PM
I added YAML support
Now you can group slaves together
or just pass "all" as an argument and it will update all groups
C
the syntax is extremely simple
Great.
---
groups:
- name: Local
slaves:
- ip: 127.0.0.1:10000
- name: Remote
slaves:
- ip: 192.168.0.1:10000
- ip: 255.255.255.0:10000
And so on
I made everything extremely easy to understand
I removed port numbering, so you can just do
slaves:
- ip: http://localhost
now
C
But honestly, are you even interested in the thing I am building?
why do you say that?
C
Because I know you are using Ansible at your organization and organizations don't exactly like change
maybe so. but I am not calling the shot
I can present the changes and befits as best i can.
that's my job
C
Well then you have something to present.
benefits
The project is basically done
C
And it is much more flexible, and much less fiddly than Ansible
i can build and test-run
C
Sure... And I need to write a README for it
i got it.. they encryption you talked about can be a selling point though
I researched it ... it's beyond my league and will not happen in the near future
My program uses encryption of such a low cost that it can update 10 slaves in the time it takes Ansible to connect even to one host
And yet it is 256 bit encryption
C
So it is as safe as it gets
it's a pity.. i can't even bring it up as a pointer to the future... I can't talk something I don't know.
you should come and live in korea.
Yeah, no... All of my family and friends are here and, besides, I like it in Serbia
C
It is rough and tough but that builds character
thanks. I will follow up on your readme.. check back to you.. with any feedback.
Sure
So far, don't worry, the program will tell you what files you need
But basically you need a secret.txt file with random content, and it needs to be identical on both the server and the slave, or else one will not be able to decrypt what the other one is sending
Also, you need a slavelist.yaml file for slave addresses
C
and on the slave you need a Scripts folder + the secret.txt file
got it. it's like a playbook
Yes, but only for syntax. I chose YAML because it is super easy
My requirements are much more direct and lenient compared to a playbook
There is only group names and slaves which belong to that group
C
I will send you an example
thanks.
Basically this is the whole syntax.

I know I could have deserialized it as a list from the get-go, but i think it is clearer to define groups: then have all of the attributes
C

Yaml Example
I will present my research on Wednesday... it's a collaboratory work with my colleagues on the same issue but with hooks, etc. It's a tough subject than expected.
You can also do "server-update all [script name]" and it will update all of the groups
Well, the best part about my program is that it is flexible. You can easily integrate it with other programs.

You could, for example, have a PHP script catch a webhook and then pass that information over to server-update
C
Which will then do all of the work
nice.
I made it with flexibility in mind
That is why I ditched the master server and focused on the server-update program
Master would be a single-use-case program
C
Which is the opposite of flexible
they can switch roles.
You can have a slave server on your master server and update localhost, just as easy
You can have server-update on all of your slaves
it is ambiguous
You can do whatever you want, however you want it
Because it is not locked down like Ansible
The Master-Server architecture is not so strict with my program
Master-Slave architecture*
So yes, full role switching is available
I will write the README today, so be on the lookout
Also, another thing you might like is my NetBox repository
Its a GUI network calculator built with Mono and GTK#
If you are having networking problems, it is a super simple, small tool you can use to do calculations
C
And it is offline, which makes more sense than having an online network calculator
ohh
that's nice
where do you the util?
keep
?
C
Im sorry, I don't understand what you mean
NetBox
it's your new repo?
I made it before Spire
C
https://github.com/DeeDee-CX330
I am checking it out now
you updated your github account

Screenshot from 2019-11-24 11-58-32.png
Screenshot from 2019-11-24 11-58-32.png
As you can see I am not exactly a great UI designer
But it works
C
And all of the logic is hand-coded
you've been busy.. this is the one you were talking about building
Yeah
C
Built it in 1 day, in total
can you create an iptable of your localhost with this?
Sure, just input your local address and CIDR number
like 192.168.0.1/24
And it will give you the host range
C
Network address
great.. haha
C
and Broadcast address
wow.. gn3 and wireshark... that can go well

Screenshot from 2019-11-24 12-02-03.png
Screenshot from 2019-11-24 12-02-03.png
C
Yeah, those are network monitors, not network calculators
it will make a handy companion
Kind of overkill for this kind of app
to have Wireshark on it
Sure... and since it is built with Mono, it can run on Windows and on Linux... you just need GTK#, and you are set
It is like a graphical library for Linux, but works on Windows too... like WinForms just ... you know... GTK
If you are on linux, you can just install mono-complete
And compile it and run it
I would have built it with .NET Core, but there are no options for GUI-s as of now
C
And Mono, although it is bottom-tier trash, works, at least
it's something I checked in a bookstore.. python gui
building
today
Yeah, with TK and such. I used that, but Python is really fiddly with low-level operations
Like XOR-ing bits and such
C# is much better for that stuff
C
I say that because all of the logic behind bit calculations is hard-coded by me, so there is no IP Calculator library there
you are losing me there...
well.. but always what you are saying a lot better than i hear from udemy instructors.
why don't you create a course on in?
it
That is because Udemy is trash unless you are a complete beginner
C
Because I am lazy and don't feel like it
you can sort out all your financial troubles
I don't even know what course id make
C
For what
hmmm
Maybe I could create a course for LISP
Since that is a thing
C
Or Clojure
you will have to talki trash and start from the beginning level.. it's where popularity can be made
just like you sadi
id
said
it's like a staging act... with crews working behind the scene
I will think about it
C
I have other things to take care of currently, but I will consider it
great!!
An idea I have for it is to basically teach people Linux by setting up Slackware from scratch, and explaining it as I go
C
Which is decent enough
25 NOV 2019 · 6:20 AM
Documentation is updated
C
Feel free to update your fork of the repo
25 NOV 2019 · 9:16 PM
how can i use you netbox?
if you are interested.. teach me do this
1. Gather Korean words as many as you can at least over 100M words from the internet.
2. Find some basic statistics of the corpus and display them visually like charts.
3. Embed the words as vectors by machine learning like word2vec and display them in 2D or 3D
You need to compile it... to compile NetBox, you can either use Mono or .NET Framework, but you mainly need GTK#
You can then run it as a normal executable
On linux, you can install mono-complete
Or do it via MonoDevelop
On Windows, you can compile it with whatever, as long as you have GTK# installed
C
No, sorry, I can't help you with that... no experience doing that
okay
can you trouble-shoot for me? I've got an ssh issue between two servers
i tried to change /etc/ssh/ssh_config #PubkeyAuthentification yes. and some others .. but it's not working
here

image.png
image.png
the target seems to be picky... some can access it and some don't seem to
Yeah... because if it has YOU as a trusted host, then it will allow you to access, if it does not, then it will not. You disabled password logins and are using only key-based logins. If it does not have your key in the trusted keys, it will not let you enter
C
Pretty self explanatory what the problem is here
i used this ssh-copy-id -i ~/.ssh/id_rsa.pub root@target ip
It doesn't matter what you used, what matters is if it worked or not... which it didn't, obviously
NetBox build documentation is updated
Also, your Spire repo is 7 commits behind mine. You really should do a pull
I think i managed to compile NetBox for you... It is compiled for Ubuntu, but I am not sure it will work completely. After all, Mono is a piece of trash, so I don't expect much.
Just make it executable and run it... it may complain about glibc, because I am on a newer system, but as I said, I compiled it for Ubuntu 18.04, so it should work

NetBox
Sorry, I got it here
That is as compiled as it will get

NetBox
For Windows, you are going to have to do it yourself since Mono cannot cross-compile from Linux to Windows
Also, due to Xamarin licencing, I have to buy a licence if I wanted to distribute my application as a statically linked, standalone binary. Therefore, this is the most I can do, which is to have it dynamically linked.
That also means that you are going to need a semi-recent version of glibc, which, I think, comes with Ubuntu 18.04 by default, but not on older systems like CentOS 7
But you probably aren't using CentOS 7 as a desktop distro anyways, so all is good
C
For Windows, it is best to follow my build instructions on GitHub if you want to compile it and use it.
Great. It's been hard to keep up lately. I've got a question about Spire, Did you write the source code entirely in C# instead of writing in shell scripts first?
26 NOV 2019 · 6:05 PM
C
Yep. Spire is written in C# from top to bottom
ㅇcool
Does NetBox work for you
?
In any case, if it does not work on your Linux machine, you can always build it as per instructions
C
For me the static compilation works, but it was painful to do it since RHEL uses a different filesystem layout, so the compiler could not find half of the libraries
I will use it often. U said ur good at python. Why not taking up mlearnig?
Oh. I got a job for u?

log.zip
Can u figure out what got wrong?
C
Why do you assume that I am interested in machine learning just because I know Python?

I know C, but am not interested in making kernels...

Python can do way more than just machine learning.
I agree. Network engineering too
How can i communicate with camera on sockets. ws ip port
Well you need a socket to receive data and then to pipe that data into OpenCV or smthn. But if it is an IP camera, OpenCV can read directly from the IP
C
Is that the job you are talking about?
First the log file
C
What log file?
Tomorrow i will lead our workshop
Kay... and?
C
Is something wrong with Spire?
I will have to set it up, First playbook, i am thinking i may set a stage for Spire for the next tasks
Okay.. well you haven't pulled the documentation to your repo yet, so please do that first before you start asking question
C
s
Okay, now on a train Talk to u after my dinner
See u then
Okay
I can make that IP camera viewer for you, if you are wondering
But, like all good things in life, it is going to come at a cost
However, I think you are already aware of that
C
I will help you with Ansible as well, if you want to
Okay
I ma here
need to eat first... but I read your readme.. what happened to the port!! it's there. I thought you have removed it.
I got a series of jobs.. i will list here and we will talk about getting it done one by one.. after all being laid out, then you can name your price.
I can't remove the port, since the slave has to listen on some port, one way or another... I just made it so you don't have to type 10000 next to the slave IP
It adds that automatically
Since the slave always listens at port 10000
C
Spire adds :10000 so you don't have to
okay..
netbox... you said you build it using mono and i thought I could just drop it in /bin/release and run some command
C
It is the same as SSH always listening on port 22... it doesn't mean that the port isn't there, it means that you do not need to know about it
okay
No, bin/Release is what you get when you compile it
C
/NetBox/bin/Release/NetBox.exe
okay
C
bin/Release is created by Mono when you compile it, and it stores the binary there
then.. what is the file you gave me today?

image.png
image.png
C
That is NetBox, but statically compiled against all of the dependencies, except for glib, so you can run it on Linux without Mono
this one
It is big because it has the complete Mono runtime and all of the deps in it
C
You don't have to touch it
where should I put the file ?
You can just run the application using Mono
C
Anywhere...its an executable
okay
But it will not work on Windows... on Windows, you have to build it yourself, since I cannot cross-compile from Linux
C
Everything is in the guide
i put it in a centos machine
Why? I told you you need a more recent version of Glibc to run it... you literally put it on the only outdated machine that cannot run it
C
But sure... call me when it errors out
okay
okay.. spire too?
I can't run it on Centos?
let's talk about my order of jobs for you.
do you need to go somewhere?
No...dude, you cannot run frameworks from 2019 on an OS that is literally 6+ years old.
C
Use Ubuntu, or at least CentOS 8
okie
so my lab server can't run your two prized works
Well I guess not, if it is CentOS 7 ... Although I have literally no idea why you did not install CentOS 8 which has been out for like 3 months now
It is like using Windows XP after Windows 7 launched
The only question would be "Why?"
C
But, you can run them on Windows 7 + and Ubuntu 18.04 +
it's my communication server.. which relies on the specific version
okay..
let's talk about your job today
if you are not going anywhere
I'd like you to stick around today... and help me out with stuffs ..
plz
I am hoping you can be my sound-board, troubleshooter and programmer ... how does that sound?
Your... sound-board?
C
What
that's ...
someone who can reason with
C
No, a sound board is an electronic board that plays sounds when you press a button
kkk
C
Okay, let's cut to the chase... what do you need done?
well you can look it up. it's from a psychology 101
I will just put it unordered
first, i need to put a start rating enabled..
C
Start rating is...? Do you mean star rating?
two I need to have my resume site cycle through colors
three I need to put one expression from news article everyday... like a daily pick
it
it's not an assignment sort of.. it's been something I'd like to have on my resume.
C
You are asking me to do web development?
star rating?
Yeah, like rating things, but instead of using numbers, like from 1 to 10, you use stars to rate stuff
Tony, you are asking me to do Web Development, which I told you I do not do
C
And even worse, you are asking me to do Front End web development, which i REALLY do not do

image.png
image.png
C
That is star rating, not start rating
i want to have a db on one of my server connected with it.. so that it can save and display accumulated ratings
sorry
my typos... they are killing me

image.png
image.png
this is where I want a daily pick displays
C
That, I can do... But it would be necessary to connect the rating to some kind of Back End, like Node, PHP or Django
all in pythong
C
This is both a Front End and a Back End issue
I was coding with Php.. i kind of want to start over
C
Python is more difficult than PHP
this all together is one order of list
let's talk shops later.. after I put them on the table first
next.. is the my ansible and your spire.
C
Okay, but keep in mind that I know very little about Front End development
it's all done.. i wan't you to work only the backend
C
Oh, super
http://pf1.36io.co/
C
Okay, then I can do that
this is the link for my resume
Second.. now... somehow.. during our migration, the db I created for my django project may have been lost..
can you check if they are there yet.. or lost for good?
if it's there.. i want it to be hosted, first maybe with heroku? or my server... whichever is feasible..
C
You don't need a massive database. Sqlite will work just fine
the reason, i am rushing this... I may have a chance at a job I am going to apply.... so it's like I am putting my house in order before the big day.
I did
it's a default db setup
I put in there hundreds of books I kept at home with images.. and some texts I got from the amazon.
so i am praying it can be found.
I will try to find it, no problem
Okay, so you need a DB to connect to your site and display the ratings delta. You need to find your Sqlite database...
C
What else?
ansible and spire
set them up only using my amazon server
for tomorrow
finally
i've got a proposition for you.
teach me network programming... based on python
it's a long-term tenured job for you
I will pay monthly
C
That one seems least urgent, so we will discuss that one later
sooo.. here they are
let's talk shops now
I think today we should work on setting up Ansible and Spire
Since the deadline is tomorrow
C
After that, we can hook your site up with a database
great
C
Okay, so Spire is much easier to set up. We should start with that, if you agree
sure
C
I will compile it on my machine and then we can move the binaries over to your server
let me organize my servers.. and I will list ips and creds here later after 30 minutes?
try to compile it on my server plz
C
Which OS are you running on there
everything should be done on the server.. so that I can review later
your preference..
ubuntu?
C
I used Fedora, which is RHEL, but sure, Ubuntu 18.04 would be neat
give me half an hour
C
Sure
ssh root@13.125.219.214
dimtony1126
is the master
it's ubuntu... I am using pem key from aws, let me know if you need it or have an option
ssh root@54.180.86.51
same as above and also ubuntu
it's slave 1
ssh root@52.79.239.222
same as above and it's Centos.
it's slave 2
all of them are amazon vms
i have ansible configured..
cd ~/ansible is where you will find the playbook... and it's where i kpet the logs too.. if you happen to ts the log and fix it, it would be better
or you can
It won't let me connect to ssh root@13.125.219.214 via ssh
C
permission denied
you don't have to touch playbooks except for troubleshooting I told you about
C
I probably need the pem certificate
I iwill..
okay
While you sort that out, I will compile Spire on slave 1 and then just transfer it over to the master
C
Since the process is identical on all machines

ebs-ansible.pem
let's do that on my server.. as i said.. so that you can set it up for me to do it again on the server .plz
C
Okay, okay
i have an idea too.. when you set it up for Spire..
C
how do i use this pem file
let's do the NetBox thing
hold on
ssh -i "spire.pem" ubuntu@ec2-13-125-219-214.ap-northeast-2.compute.amazonaws.com

spire.pem
for the master you will need spire.pem
for the other two.. use the ebs-ansible.pem
first ubuntu.. you can switch to root from there
Spire built on master
All working
Gonna build it on all of the slaves too
C
Tony, Slave 2 is Amazon Linux, not Ubuntu
yeah.. it's yum
not apt-get
Amazon AMI doesn't have dotnet...
C
I guess we are just going to have to use only 1 slave for now
then lets use the do server
159.89.192.225
C
Already set up everything on Master and on Slave 1
use that as slave 2
C
what is the password?
or can you do my buntun at work?
Nah, I can set up a slave on the master
C
have localhost be the slave
i meant the ubuntu we used to optimization
remember?
C
Oh, sure
I can give you the teamview
Can we reach it via SSH?
C
Yeah, that one can be the master, and you AWS servers can be slaves
Here

20191126_183116.jpg
20191126_183116.jpg
C
You want that to be the master or the slave?
slave
slave 2
Can it be accessed via SSH>
?
Tell me
C
what do you want the slaves to do?
i will trigger webhook to automate the process
Okay
I will test everything
C
You can basically integrate server-update with your webhook
i will push to a remote repo... through a github webhook..
yess..
hold on
for now it's ansible
sorry.. it's webhook

image.png
image.png
this is the setup
well I am wrong about our master..
i set it up to one of the slaves.
so I will change the playload url to our master
i will move the repo to our master
C
Enable port 10000 on slave 2
sure
you got it past ssh thing?
Via TeamViewer
I set up slave on it
C
Just need you to open port 10000 for me
how do I do that?
I keep getting connection refused errors
Are you behind a router at your office?
If so, you will have to tell it to forward port 10000
That is why I said it is best to use that as the master
C
The Ubuntu we used for optimization
no idea in that area
I need you to install flask server on our master for the webhook to work
Wait, we need to resolve the issues first
One is timing out and the other one gives me a connection refused error
Dammit
C
All of them are IPv6 and not IPv4
i am going to get a few winks of sleep and will talk to you m,aybe an hour later.
C
I will try to see why connecting does not work
okay
Not going well
Requests keep timing out, which means that it does not allow any connections at all, or is dropping them
If I connect from inside of a network, it all works fine
But nothing outside can reach the slaves
All of the slaves are listening, but routers seem to not be configured to let the packets pass to and fro from the slaves
The server should return a 404 Not Found error when opened in a browser, but it returns Connection Timed Out
That is not a problem I can fix, since I would need to log in to the router
And/Or your AWS instance
Not even ping works on your AWS instances
I can ping your office server, but port 10000 still gives me a Connection Timed Out or Connection Refused errors
Error Timed Out means that something is there but it is not passing through
Firewall is not blocking it since I allowed all on port 10000 on all of the slaves
So it must be the router, or the internal AWS firewall
This is not something I can fix from here
Since I don't know any of the passwords
I will try to fix Ansible until you get back
I can't find the ansible directory on any of the servers
Which server is it on?
God damn TeamViewer and its god damn keyboard shennanigans
I am going to need your help on this one Tony... you are the only one who can set up forwarding in this situation
Found Ansible
It seems to be a host key error
You aren't allowed to connect using your current keys in ~/.ssh
SSH works when I use the keys located on the system, but when Ansible uses them, it gets Access Denied
Also, you do not have project.git in any of the /var/root/repos directories
I think it is failing there
Which project is this, then
I got it to connect successfully
However, it cannot find project.git on any of the servers... I am not sure what that project is
Also, one of the hosts is not accepting your key as valid for ssh connection
So there is also that...
To put it bluntly
Something is rotten in the state of Denmark
I feel like there are a lot of things misconfigured here
Too many things, for that matter
First, all of your AWS instances are locked and don't have any kind of port forwarding enabled.

Second, your servers cannot talk to one another for one reason or another.

3rd. Ansible seems utterly broken

4th. I cannot do anything because I need your access to do anything

5th. I cannot make anything because it would not work anyway, since your AWS instances are locked to the outside world
Here is the deal:

Spire is up and running on all of the slaves and on the master
You need to enable port forwarding for port 10000 for each of them so they can interact with the outside world
That is not something that I can do, unfortunately
I fixed your Ansbile install on the Amazon Linux instance, but there is a problem with SSH keys and the git repo which I cannot solve without your assitance
C
As for the rest, we can discuss it when you get back
my
Hi
for aws,

image.png
image.png
mine is a free tier and doesn't offer the service

image.png
image.png
I will have create NAT and so on, but can't... then what are other options?

image.png
image.png
Instead, I changed /etc/sysctl.conf to allow forwarding
I am working on the inbound rule..
iptables -t nat -A PREROUTING -p tcp — dport 10000 -j DNAT — to-destination 206.189.85.199:22
I guess.. this is the far I can go.. I and you should not touch the server anymore... as I need to run a test on the current configuration for this afternoo.
n
i placed a portforwarding.. to 192.168.13.188 via dev.treeter.net -p 10022
that's the ubuntu at my work you worked on yesterday..
27 NOV 2019 · 5:52 PM
hi
I got two hours of presentation as they keep dragging on on what I wasn't able to implement

20191127_175832.jpg
20191127_175832.jpg
Another option is to have the slave running on the same PC as the master and you can do the demonstration via localhost
Since we are running out of time, You have it set up on all of the servers already
Just make sure you update the local group or put just
http://localhost
in the slavelist
I am afraid we ran out of time to connect all of the slaves together, so this is the only clutch option you have
I enabled both the slave and the master on all of the servers as a safeguard against this kind of problem
So you can still save it
IF you, by any chance, did enable port forwarding, then all should work, because all of the slaves are up and running already
As for Ansible, i could not get it to work because it couldn't reach any of the hosts or you had Access Denied issues
C
I am really sorry I couldn't have done more
did you check the vpn?
that's all right.. I've got it all handled...
so port 10022 is open on our network
and the vpn is provided.. I don't know if you can use it.. at all.. I mean is... without being detected that you are not me.
C
I cannot... VPN-s log all traffic... they will see a Serbian IP
okay
C
And I would need a way to connect, and that would take time
find some way.. this is how you and I can work together.
two things... then I will connect to my work pc through vpn.. you can connect with me through teamviewer
they recommend ultravpn or something... I need it to set it up.. do you have a solution?
C
The only way for your VPN provider to not know who I am is for me to tunnel through Tor, but that is going to raise a lot more red flags... Worst case scenario, I can get accused of unauthorized access to a PC with unknown intent, which is basically cybercrime
you connect to my pc and from there to our work pc..
I think that will work
C
That is much safer
is there a gig to do that? I can't buy a fully functional machine..
my ubuntu machine is the size of a tv converter box ... very quiet. I can buy something similar or smaller.
can we do that first?
you set it up at my work pc, through teamviewer then we will try to pay out this scenario
So you want to go with the localhost route?
Size and power of the machine does not matter
Id like a small PC, to be honest
If my PC was the size of a converter box, id be a happy man
C
Okay, so what do you want us to do?7
are you good to go now?
le'ts do this now.. before I fell asleep.
908 498 614 /// kru279
C
What are we doing exactly?
the things you said about setting up a localhost
Ooooh
sure
C
Its already set up, but kay
before that, setting up the vpn
C
Maximum number of connections reached
my work pc is the server.. and I will install client on my laptop or home pc
go ahead
It is telling me you are using a newer version of TeamViewer and that I should update
This is why I hate TeamViewer
More problems than benefits
All around
C
Why not do it like this:

I compile both the slave and the server for both windows and linux. You can then take the windows version, and you already have a Linux version running on the Ubuntu server
all right.
you need to connect my ubuntu with my pcs
Tony, why not just have both the slave and the master on the Ubuntu server
Then you connect to the Ubuntu server and do the demonstration
That is the option I had in mind
C
Everything is already up and running on there
I have trouble connecting to it from outside.
Because the router probably does not have a port forwarded for it, or it is behind the VPN... my idea was to prepare a PC, any PC that you can use, for the demonstration, by running both the slave and server-update on it
C
Look... which PC are you going to use for the presentation?
it's my Windows pc.. of course. The linux is for my testing... whatever.
it is
Then let us set everything up on your Windows PC
Lets not create any unnecessary troubles
If you are going to use your Windows PC for the presentation, then lets set up both the slave and the master on it
C
And server-update so that it can be used on Localhost
okay.. how about vpn..?
C
Why VPN? IF you are going to have that PC with you for the presentation
I was about to setup using ultravpn.. which is recommend.. but I am hoping you can recommend
C
If that is recommended, then use that
for you to connect to it someday
C
Let us focus on the things at hand
okay
go ahead
You are going to have your Windows PC with you and do the presentation on it... then, we should set it up so that it works locally only
C
Spire, that is
i got a message from the company I wish to work for.. to send them my resume and portfolio too
C
One thing at a time, Tony
just now.. can you imagine???? this is like a sign or something.
C
I am going to need to go soon, so I will prepare everything for you and send it as a zip file so you can do the demo on your Windows PC
oops.
Here... everything set up
C
Just let it upload
upload where?
In chat
C
You have everything set up... I ported the syntax to Windows as best as I could
you mean Spire?
Change it, fiddle with it, and have everything stick only to localhost
Yes
Set everything up locally so that it works guaranteed when you demonstrate it from that computer
I already added localhost AND 127.0.0.1, which is localhost, to the slavelist file
C
Change it, if you need to
okay. for exampl3 192.168.13.161?
which is my linux
Just localhost is fine

Demo.zip
C
... Tony, localhost is only the local PC
how about vms in that pc?
C
Sure
that's a local too?
Just make sure you have all of the addresses correct
Not exactly, they are local, but not on the same interface
C
But there should be no obstruction between them
so how do i connect with them?
Just make sure you have all of the VM-s open
Dude, why are you asking me this?
C
You connect to them just as you connect to anything else
okay.
Literally google it
C
Instead of having me type something for half an hour
haha .. when are you coming back to help me with portfolio?
You have Windows binaries there... you can get Linux binaries from any server I worked on, because you have both server-update and the slave on all of them
When we are finished with this
Also, I have other things to do today
And it is my birthday
C
So I am trying not to waste time here
Oh.. Happy B boy!!
congrats on the numbers!!
Thanks
I will send you Linux binaries for Spire
And the rest is up to you
C
After that should be enough for you to make a demo, using either just your Windows PC or your PC + some VM-s on top of it
my demo was today.
C
Then why are we doing this exactly?
i don't know you were rushing it.
...
Because you said you need to set it up
...
C
Jesus
well... gee.
i will send you usd50 for your birthday.. direct payment.
C
Tony, how much time do we have to make this work?
which one?
Spire
C
I literally thought you need to set it up today
let's talk about Spire next time
I need a big break from todday's work
Okay
No problem
What should we work on then?
C
Portfolio?
yeah
And thank you for wishing me a happy B day.. .you are actually the first person to do that today
Okay, so portfolio it is
We can do it via PHP or via Python... but I am going to need a copy of your site
So I can work on it from here
Either way
I will be back later... make sure to tell me how you want it done, which language and all of the features you want
We can also get on to finding your lost DB
C
Today
great!!!
can you do this??? on your birthday?
where are we?
I went out to eat
I am at my house
Now
I have no idea where you are
I can do this... and yes, on my birthday
C
I will make a simple Flask server that will serve your page and connect it to SQLite
sure thanks.
i am going to zip it.
C
No problem
here you are

docs.rar
currently it's hosted on github.. I am thinking to connect it to my server...
or as you said.. host it on my server.. but I will manage the codes as usual in my github... one as origin the other on the server as live or web or something
C
I think GitHub only allows static pages and you won't be able to host it if it has any kind of backend
True
C
So, what do you want the backend to be in? C#, Python, PHP...?
i was thinking maybe.. we can be smart and whenever there are changes to our source code, git it a tag and put in a docs folder and push it to github
you can host a blog, which can be updated as you create diaries and such.
well, I won't mind your way of doing it. less complicating..we can manage the source codes just like we do with github
C
Tony, there are a bunch of PHP files in here... why not just continue with PHP?
the company I am applying for is not looking for a php coder.. but a python coder
You do realize that I would have to rewrite everything in Python then?
Literally everything
C
Basically make the site again
just the part please...
C
I would, but here is the thing... Flask cannot serve PHP
there you go
C
That means that all of the logic would have to be done in Python and all PHP should be removed
we can determine the level of python code required or necessary to create the stuffs I told you about
okay
C
It is not that... we cant have any PHP code or else it will all break
can you comment it out
C
Not without breaking the site... a lot of site elements are rendered in PHP
i was afraid of this.
do you want the rest of php codes?
C
Here is what I can do... I can try and render only index.html in flask
I guess not.. it would be more difficult for you .
okay
I've got a json file
for the texts..

resume.json
here it is
Okay, here is how it is going to go
I will make all of the ratings buttons
That will send the rating value to a PHP script
Which will then store it in a database
And I will make PHP display an average among all ratings
But, since we are going to be working with PHP, I am going to need to set up and environment
Mainly Docker
Since I don't plan on hosting any sites on my laptop as of yet
C
Does that sound okay?
sure..
Since if we did this in Python, we would have to do a complete rewrite
Of the entire site
And I am not a fan of that idea
However
They are looking for a Python programmer
So what I do might be pointless
C
So we are in a deadlock here
kkk.. you are getting the point
but plz go on
I am working on other stuffs
C
So I should add the rating system in PHP?
let's stick with python
So I should rewrite everything in Python?
That is going to take time, man
C
Like, not a small amount of time...
I don't know what to say.
If this was just plain HTML/CSS/JS, it would have been easy
But if I wanted to use Flask, I would have to do a complete rewrite
C
Unless there is an option that can serve both Python AND PHP at the same time
I wish there is one..
Nope... every answer says the same thing
Flask cant process PHP
Maybe Django can?
Django, supposedly can, if you hack Apache a lot and don't break any Django rules with PHP and vice versa
I don't like the sound of that, frankly
C
So I guess there are two options...

Rewrite everything in Python or

Continue with PHP
kks.. well..I was thinking you can put most of html codes in the template... and the parts where db is required to be coded in python
Let me check something first
Okay.. so, you have resume.php
Which I assume is your resume
That we cannot render
However, Index.html
tonyresume.html
we CAN render
Since they have no PHP code in them
So... here is an option
We make a single-page resume
C
Out of Index.html
what are you talking about?
Rendered in flask
index.html has no PHP code in it
and neither does tonyresume.html
C
only resume.php has php code in it
it's there as a orhphand file
C
That means we can render index.html, where the ratings are, in Flask
this is a static page without the actual php codes
Yes
C
Which means we can render it in Flask
that's what I was telling you.
three parts
I know, but keep in mind that all of your PHP pages will break
C
When ran on flask
the star rating, the change of color/background image at some intervals
and the pick of topics each day from internet...
Okay... we can do this
First, the star rating
C
I need to set up a Flask environment
GREAT!!
C
It won't be done today, but I will see what I can do
I wish I can be helpful
28 NOV 2019 · 6:18 AM
Sit back and relax, let me handle it and if you can help, I will be sure to tell you and ask for your help
So, about NetBox
You wanna build it?
I got your site to work
C
I found the submit buttons and I am going to turn them into post requests
Wow
First, I need to set up a DB
C
THis is gonna go well
he
you are up
?
I am going to adjust my subdomain to point to the site?
28 NOV 2019 · 7:39 PM
Hi
C
?
G morning
Good morning to you too
Ayy, it works
C
I got your rating system to work
Great, where can i see?
I will send you the entire python3 venv
Needless to say, you are gonna have to decorate it yourself

Screenshot from 2019-11-28 12-45-40.png
Screenshot from 2019-11-28 12-45-40.png
But database works, connection works, and it even checks to see if there are ratings or not
That is the whole virtual environment packaged
Set it to whichever port you want and such

Site.zip
You can run it by extracting it, doing source SiteVenv/bin/activate
then going into the SiteVenv directory and running
python3 server.py
The only installed thing in that venv is Flask, so if something does not work, just do
C
pip3 install flask
can I set my subdomain to the server running the site?
You can do whatever you want
Now, for the other options... picture switching and random articles
We can do picture switching
But I am not sure about random articles
You would have to pick a site so I can scrape it... it is not possible to arbitrarily scrape any page for content
Since you need to know the layout in order to scrape it, and every page has a different layout
But, so far, rating system works and looks nice
Although if you are not experienced with Python, the syntax I used might be a bit... arcane
You there?
Tony?
C
What is happening to your profile?
yes
i am googling for wisdom apis
it's not the mode that counts.. what it does and how does matters more.. here's my candidate https://everydaypower.com/
Tony, what is going on with your profile? Where is that nice profile pic you had
C
You are scaring me
or a book or New York Times's best seller
what do you mean?
You had a nice profile picture and now it is just T
C
Just blank
profile pic ......
where ???
send me the screen capture
What happened?

Screenshot from 2019-11-28 15-24-28.png
Screenshot from 2019-11-28 15-24-28.png
Of course, if you just wanna use an API, then that is fine, we can do that no problem
But, of course, we have to talk payment
How much all of this is going to be worth
C
Since you put me in a though spot, as I am not a web developer
i thought you were volunteering... but you can name your price. I will consider it
You go first
Since I don't know how web dev jobs go
C
price related
what do you mean dev jobs?
You are more of an expert in that field
We are doing web development... I don't know how much web development, or these kinds of jobs, are paid
C
So you name your price first
you are not working on ui/ux.. you are a programmer
Back End is still web development
C
It certainly aint systems programming
I have no idea too.
C
And it is definitely not dev/ops
sometimes you surprise me.
C
Why>
you seem to test me sometime.. here and there
we've been doing this for the last couple of months now...definitely more than a month now
well.. you can stop working on this.
I hate being in the spot too.
I didn't even get a thank you from you.. Dimitrij
I thanked you for every nice thing you did, even like 3 times for the birthday gift
C
How can you say that...
really? when?
C
Literally scroll up
I thought you didn't see who sent you.
Dim,,, I really appreciate your presence here.
but it's a cultural thing maybe.
it would be easier if you let me know how much you want for this..
C
I did, and I said thanks... and you were the one who laid out the whole project, setting up Spire and Ansible, Portfolio thing and teaching you how to do network programming in Python and it was you who asked me how much I wanted for the whole thing, which I brushed off because I wanted to do something first, before talking about any kind of price
so what happened to the profile pic?
C
I have no idea
i think you should provide me with other ways of contacting you .. except the github account.
I have no idea how much to ask for since it is like 5 different jobs and I am not familiar with how pricing goes for web development
C
That is why I am asking you to tell me how much do you wanna give for the whole package
I put down one star rating for a freelancer and he said he reported me.. i don't know for what.
C
I know you will make a fair judgement
for whole package what?
including the network programming?
Setting up Spire and Ansible, in the future, this web development

Network programming in python is going to take a long time, since you asked me to teach you, so we can leave that out for now
We missed one deadline for Ansible, but Spire is finished, and can be ready for the next demonstration
C
I don't know about reporting, I never had trouble with anyone
As I have put down on his review, he was not able to fulfill any of the said project details nor his promised deadline, due to some bogus excuses. One time, he said the whole town was brownout or blackout. Then he claimed my creds I shared with him to access the project server was causing him problems, but all others including me has no trouble with it. Then I offered him to get out of the deal with me so that I can reassign.. he refused but said he got in to the server. No other disccussion about his progress or more details about his job has followed since. Then on the d-day I confronted him, but he claimed he's working full time on it, but after 4 days later.. nothing. then he claims he got out of hospital..
What did the guy do to deserve 1 star O.O
Oh...
C
Wait, what was he working on?
this is what I wrote the freelancer staff... who asked me what happened when I closed the project I hired him for
ansible.. but he never done anything
You hired an unknown guy to handle your SSH keys and gave him access to your servers...
Bad move, Tony
System Administration requires a lot of trust
C
I would not be surprised if he used your keys to do something he shouldn't
it was one of my testing server... I killed it yesterday
Smart move
C
Well, if anything, I charge for my work, but, as you know, the work gets done, pronto
Dimitri.. I don't know how you think of me.. but you got more details than all of my employers together.
about me
I am starting fresh here.. and want a job position where I can really achieve something. I am hoping you can get paid handsomely when my paycheck fattens, so consider it.. it's a business but on a fairly good level of trust between us.
Also you gotta really help me.. not just getting by.. when i score, you score too.
hey are you there?
Yeah, I'm here
I am trying to help you Tony
As much as I can
I, however, don't know, and am not versed in everything
C
But keep in mind that I still need to eat and pay the bills, so I have to work, if not for you, then for someone else... I am, however, always dedicating my free time to working with you
I know.. it's not that you are my super hero, but sometimes you overestimate me. I am having hard time keeping up
I used your .net approach ... and it took me all of my free time I can squeeze at my work
C
That is odd, because it is much simpler than Ansible and only requires little configuration
well, i call the script, it says requires argument or something.
Of course, I made a mistake of something.
It depends on how you structure the script... it has little to do with Spire
Spire just executes a script, providing no arguments... you can, for example, then execute a script which will, in turn, execute a different script with a set of arguments
It is made to be that way
C
Spire, by itself, is extremely simple to use
yes.. your manual is very simple
Dim, let's talk about your fee and our work.
I really have to do some other work.. because they are going to to test me.. or something
If they test, you you better be ready... And, if you want, I can make the Flask program easier to understand, or at least, explain to you what it does... if you looked at it, it does seem a bit arcane
C
Okay... what do you think the price of my work should be?
okay.. because I will show them the work and codes
along with their assignment in deep learning
IF you show them my code, they are going to flip out... and if you don't know what it does, how and why, it is going to be a bit...awkward
I am going to tidy it all up and comment it, so you know what is going on
C
Il send you a new file to replace server.py with, and I will heavily comment it so you know what is going on
great.. let's find a site to do the internet scraping
You do that... its your portfolio, not mine
So you choose the site
C
Preferably one with an API or smthn
let me continue.. I stopped searching when you mentioned your fee.. ....
I am still always surprised that you get surprised when I say that I don't do stuff for free
Sure, we are making something nice that will potentially benefit both of us in the future
But remember, Tony, it is your resume and your future career advancement, not mine
And, I also have to pay the bills right now and eat right now... this is my job, and this is how I earn my living
I can't live off promises
C
And you know that
i know.. but why in the middle of a project .. you waited this long.. we can settle this later when it 's done
You asked me how much before we even began
Okay, Tony, lets settle this then
C
How much are you offering?
50
C
Sure
you are my hero.. thanks
can I go without creating a milestone?
I will pay through their milestone system, but would do it when you are done.

server.py
You can just make a direct payment
C
It is the easiest way
sure ..
There you go
Commented
C
Hope it helps
thanks
C
Let me know when you decide which site you wanna scrape... It doesn't have to be super complicated, maybe quotes of the day or smthn
yeah
https://everydaypower.com/
C
This is going to be hard to scrape
I have created a new droplet
C
No API... gonna have to raw scrape... which means a lot of things can go wrong
okay
How about this?
https://quotes.rest/
Random quotes, free API
JSON
C
Simple enough, yet effective
okay.. you hit the bulls eye
can you do this on site? I mean on a server?
C
Dude, don't make this more difficult for me
okay.
C
I have VS Code and everything set up here, I really don't wanna program on the terminal
I don't like a complication not until any day soon
sure..
Damn... can't test the scraper
C
because there is a 10 requests per day limit
how about we put a text-rich book in a db as our scraper's dataset
C
Why not just have a file with the whole book then... or a file with bunch of quotes
yes..
C
Easy enough
then let's take a one more step and we will provide an api
how is that?
Yeah... no
Unless you want to have just get requests
But here is something you can do
Compile a small file with random quotes you like
and I will display it
C
I will even create your API to fetch quotes
okay
haha
C
Simple text file, separate quotes by newlines
you are so resourceful .. I wish I can work with you here in korea
I too.. but it is how it is
Now go make that file
You can add more to it later
C
But we need a starter
{
"quotes": [
{
"quote": "Life isn’t about getting and having, it’s about giving and being.",
"author": "Kevin Kruse"
},
{
"quote": "Whatever the mind of man can conceive and believe, it can achieve.",
"author": "Napoleon Hill"
},
{
"quote": "Strive not to be a success, but rather to be of value.",
"author": "Albert Einstein"
},
{
"quote": "Two roads diverged in a wood, and I—I took the one less traveled by, And that has made all the difference.",
"author": "Robert Frost"
},
{
"quote": "I attribute my success to this: I never gave or took any excuse.",
"author": "Florence Nightingale"
},
{
"quote": "You miss 100% of the shots you don’t take.",
"author": "Wayne Gretzky"
},
{
"quote": "I’ve missed more than 9000 shots in my career. I’ve lost almost 300 games. 26 times I’ve been trusted to take the game winning shot and missed. I’ve failed over and over and over again in my life. And that is why I succeed.",
"author": "Michael Jordan"
},
{
"quote": "The most difficult thing is the decision to act, the rest is merely tenacity.",
"author": "Amelia Earhart"
},
{
"quote": "Every strike brings me closer to the next home run.",
"author": "Babe Ruth"
},
{
"quote": "Definiteness of purpose is the starting point of all achievement.",
"author": "W. Clement Stone"
},
{
"quote": "We must balance conspicuous consumption with conscious capitalism.",
"author": "Kevin Kruse"
},
{
"quote": "Life is what happens to you while you’re busy making other plans.",
"author": "John Lennon"
},
{
"quote": "We become what we think about.",
"author": "Earl Nightingale"
},
{
"quote": "Twenty years from now you will be more disappointed by the things that you didn’t do than by the ones you did do, so throw off the bowlines, sail away from safe harbor, catch the trade winds in your sails. Explore, Dream, Discover.",
"author": "Mark Twain"
},
{
"quote": "Life is 10% what happens to me and 90% of how I react to it.",
"author": "Charles Swindoll"
},
{
"quote": "The most common way people give up their power is by thinking they don’t have any.",
"author": "Alice Walker"
},
{
"quote": "The mind is everything. What you think you become.",
"author": "Buddha"
},
{
"quote": "The best time to plant a tree was 20 years ago. The second best time is now.",
"author": "Chinese Proverb"
},
{
"quote": "An unexamined life is not worth living.",
"author": "Socrates"
},
{
"quote": "Eighty percent of success is showing up.",
"author": "Woody Allen"
},
{
"quote": "Your time is limited, so don’t waste it living someone else’s life.",
"author": "Steve Jobs"
},
{
"quote": "Winning isn’t everything, but wanting to win is.",
"author": "Vince Lombardi"
},
{
"quote": "I am not a product of my circumstances. I am a product of my decisions.",
"author": "Stephen Covey"
},
{
"quote": "Every child is an artist. The problem is how to remain an artist once he grows up.",
"author": "Pablo Picasso"
},
{
"quote": "You can never cross the ocean until you have the courage to lose sight of the shore.",
"author": "Christopher Columbus"
},
{
"quote": "I’ve learned that people will forget what you said, people will forget what you did, but people will never forget how you made them feel.",
"author": "Maya Angelou"
},
{
"quote": "Either you run the day, or the day runs you.",
"author": "Jim Rohn"
},
{
"quote": "Whether you think you can or you think you can’t, you’re right.",
"author": "Henry Ford"
},
{
"quote": "The two most important days in your life are the day you are born and the day you find out why.",
"author": "Mark Twain"
},
{
"quote": "Whatever you can do, or dream you can, begin it. Boldness has genius, power and magic in it.",
"author": "Johann Wolfgang von Goethe"
},
{
"quote": "The best revenge is massive success.",
"author": "Frank Sinatra"
},
{
"quote": "People often say that motivation doesn’t last. Well, neither does bathing. That’s why we recommend it daily.",
"author": "Zig Ziglar"
},
{
"quote": "Life shrinks or expands in proportion to one’s courage.",
"author": "Anais Nin"
},
{
"quote": "If you hear a voice within you say “you cannot paint,” then by all means paint and that voice will be silenced.",
"author": "Vincent Van Gogh"
},
{
"quote": "There is only one way to avoid criticism: do nothing, say nothing, and be nothing.",
"author": "Aristotle"
},
{
"quote": "Ask and it will be given to you; search, and you will find; knock and the door will be opened for you.",
"author": "Jesus"
},
{
"quote": "The only person you are destined to become is the person you decide to be.",
"author": "Ralph Waldo Emerson"
},
{
"quote": "Go confidently in the direction of your dreams. Live the life you have imagined.",
"author": "Henry David Thoreau"
},
{
"quote": "When I stand before God at the end of my life, I would hope that I would not have a single bit of talent left and could say, I used everything you gave me.",
"author": "Erma Bombeck"
},
{
"quote": "Few things can help an individual more than to place responsibility on him, and to let him know that you trust him.",
"author": "Booker T. Washington"
},
{
"quote": "Certain things catch your eye, but pursue only those that capture the heart.",
"author": " Ancient Indian Proverb"
},
{
"quote": "Believe you can and you’re halfway there.",
"author": "Theodore Roosevelt"
},
{
"quote": "Everything you’ve ever wanted is on the other side of fear.",
"author": "George Addair"
},
{
"quote": "We can easily forgive a child who is afraid of the dark; the real tragedy of life is when men are afraid of the light.",
"author": "Plato"
},
{
"quote": "Teach thy tongue to say, “I do not know,” and thous shalt progress.",
"author": "Maimonides"
},
{
"quote": "Start where you are. Use what you have. Do what you can.",
"author": "Arthur Ashe"
},
{
"quote": "When I was 5 years old, my mother always told me that happiness was the key to life. When I went to school, they asked me what I wanted to be when I grew up. I wrote down ‘happy’. They told me I didn’t understand the assignment, and I told them they didn’t understand life.",
"author": "John Lennon"
},
{
"quote": "Fall seven times and stand up eight.",
"author": "Japanese Proverb"
},
{
"quote": "When one door of happiness closes, another opens, but often we look so long at the closed door that we do not see the one that has been opened for us.",
"author": "Helen Keller"
},
{
"quote": "Everything has beauty, but not everyone can see.",
"author": "Confucius"
},
{
"quote": "How wonderful it is that nobody need wait a single moment before starting to improve the world.",
"author": "Anne Frank"
},
{
"quote": "When I let go of what I am, I become what I might be.",
"author": "Lao Tzu"
},
{
"quote": "Life is not measured by the number of breaths we take, but by the moments that take our breath away.",
"author": "Maya Angelou"
},
{
"quote": "Happiness is not something readymade. It comes from your own actions.",
"author": "Dalai Lama"
},
{
"quote": "If you’re offered a seat on a rocket ship, don’t ask what seat! Just get on.",
"author": "Sheryl Sandberg"
},
{
"quote": "First, have a definite, clear practical ideal; a goal, an objective. Second, have the necessary means to achieve your ends; wisdom, money, materials, and methods. Third, adjust all your means to that end.",
"author": "Aristotle"
},
{
"quote": "If the wind will not serve, take to the oars.",
"author": "Latin Proverb"
},
{
"quote": "You can’t fall if you don’t climb. But there’s no joy in living your whole life on the ground.",
"author": "Unknown"
},
{
"quote": "We must believe that we are gifted for something, and that this thing, at whatever cost, must be attained.",
"author": "Marie Curie"
},
{
"quote": "Too many of us are not living our dreams because we are living our fears.",
"author": "Les Brown"
},
{
"quote": "Challenges are what make life interesting and overcoming them is what makes life meaningful.",
"author": "Joshua J. Marine"
},
{
"quote": "If you want to lift yourself up, lift up someone else.",
"author": "Booker T. Washington"
},
{
"quote": "I have been impressed with the urgency of doing. Knowing is not enough; we must apply. Being willing is not enough; we must do.",
"author": "Leonardo da Vinci"
},
{
"quote": "Limitations live only in our minds. But if we use our imaginations, our possibilities become limitless.",
"author": "Jamie Paolinetti"
},
{
"quote": "You take your life in your own hands, and what happens? A terrible thing, no one to blame.",
"author": "Erica Jong"
},
{
"quote": "What’s money? A man is a success if he gets up in the morning and goes to bed at night and in between does what he wants to do.",
"author": "Bob Dylan"
},
{
"quote": "I didn’t fail the test. I just found 100 ways to do it wrong.",
"author": "Benjamin Franklin"
},
{
"quote": "In order to succeed, your desire for success should be greater than your fear of failure.",
"author": "Bill Cosby"
},
{
"quote": "A person who never made a mistake never tried anything new.",
"author": " Albert Einstein"
},
{
"quote": "The person who says it cannot be done should not interrupt the person who is doing it.",
"author": "Chinese Proverb"
},
{
"quote": "There are no traffic jams along the extra mile.",
"author": "Roger Staubach"
},
{
"quote": "It is never too late to be what you might have been.",
"author": "George Eliot"
},
{
"quote": "You become what you believe.",
"author": "Oprah Winfrey"
},
{
"quote": "I would rather die of passion than of boredom.",
"author": "Vincent van Gogh"
},
{
"quote": "A truly rich man is one whose children run into his arms when his hands are empty.",
"author": "Unknown"
},
{
"quote": "It is not what you do for your children, but what you have taught them to do for themselves, that will make them successful human beings.",
"author": "Ann Landers"
},
{
"quote": "If you want your children to turn out well, spend twice as much time with them, and half as much money.",
"author": "Abigail Van Buren"
},
{
"quote": "Build your own dreams, or someone else will hire you to build theirs.",
"author": "Farrah Gray"
},
{
"quote": "The battles that count aren’t the ones for gold medals. The struggles within yourself–the invisible battles inside all of us–that’s where it’s at.",
"author": "Jesse Owens"
},
{
"quote": "Education costs money. But then so does ignorance.",
"author": "Sir Claus Moser"
},
{
"quote": "I have learned over the years that when one’s mind is made up, this diminishes fear.",
"author": "Rosa Parks"
},
{
"quote": "It does not matter how slowly you go as long as you do not stop.",
"author": "Confucius"
},
{
"quote": "If you look at what you have in life, you’ll always have more. If you look at what you don’t have in life, you’ll never have enough.",
"author": "Oprah Winfrey"
},
{
"quote": "Remember that not getting what you want is sometimes a wonderful stroke of luck.",
"author": "Dalai Lama"
},
{
"quote": "You can’t use up creativity. The more you use, the more you have.",
"author": "Maya Angelou"
},
{
"quote": "Dream big and dare to fail.",
"author": "Norman Vaughan"
},
{
"quote": "Our lives begin to end the day we become silent about things that matter.",
"author": "Martin Luther King Jr."
},
{
"quote": "Do what you can, where you are, with what you have.",
"author": "Teddy Roosevelt"
},
{
"quote": "If you do what you’ve always done, you’ll get what you’ve always gotten.",
"author": "Tony Robbins"
},
{
"quote": "Dreaming, after all, is a form of planning.",
"author": "Gloria Steinem"
},
{
"quote": "It’s your place in the world; it’s your life. Go on and do all you can with it, and make it the life you want to live.",
"author": "Mae Jemison"
},
{
"quote": "You may be disappointed if you fail, but you are doomed if you don’t try.",
"author": "Beverly Sills"
},
{
"quote": "Remember no one can make you feel inferior without your consent.",
"author": "Eleanor Roosevelt"
},
{
"quote": "Life is what we make it, always has been, always will be.",
"author": "Grandma Moses"
},
{
"quote": "The question isn’t who is going to let me; it’s who is going to stop me.",
"author": "Ayn Rand"
},
{
"quote": "When everything seems to be going against you, remember that the airplane takes off against the wind, not with it.",
"author": "Henry Ford"
},
{
"quote": "It’s not the years in your life that count. It’s the life in your years.",
"author": "Abraham Lincoln"
},
{
"quote": "Change your thoughts and you change your world.",
"author": "Norman Vincent Peale"
},
{
"quote": "Either write something worth reading or do something worth writing.",
"author": "Benjamin Franklin"
},
{
"quote": "Nothing is impossible, the word itself says, “I’m possible!”",
"author": "–Audrey Hepburn"
},
{
"quote": "The only way to do great work is to love what you do.",
"author": "Steve Jobs"
},
{
"quote": "If you can dream it, you can achieve it.",
"author": "Zig Ziglar"
}
]
}
sorry.. I meant to give you a file
https://gist.github.com/b1nary/ea8fff806095bcedacce
Loving it

Screenshot from 2019-11-28 18-52-51.png
Screenshot from 2019-11-28 18-52-51.png
Nice, now format it like a normal file
like this
[quote] - [author]

quotes.txt
Works

Screenshot from 2019-11-28 18-59-09.png
Screenshot from 2019-11-28 18-59-09.png
I put like 10 quotes in

Screenshot from 2019-11-28 18-59-48.png
Screenshot from 2019-11-28 18-59-48.png
You can add more, if you want, just follow the same design pattern
Now for the API
API works
Nearly done with this
Now, if you go to [yoursite]/quote
You will get a random quote
Tony, wake up
We are finishing this
Better get those $50 ready, BOI
Just kidding
C
And not, at the same time... because we can finish this today
haha
yes...... GREAT
I was busy somewhere
Do$$ars
Kidding
You are gonna have to tiny everything up with
Ja�️aScript
C
But it all works
29 NOV 2019 · 6:20 PM
Choose the pictures you want to have randomized
C
And I will add those today
you got it it the docs/images folder
Those are the ones you wanna shuffle?
C
Okay, Il to that today
it's background images... with conffee brewing, giraffe drinking water, a street food stall... and bicycle lying on the side..
yup... i am leaving work now.. talk to you soon
Sure
C
Il make them switch every hour, for starters
29 NOV 2019 · 10:52 PM
Finished
Now, every minute, the picture will change
I am going to set that to every hour
For good measure
So... all in all, you better get those 50$ ready
Because your resume is finished
I won't be mad if you throw in a little extra for good measure smile emoji
I added all of the nice things a good Python programmer should use, such as os integration, threading, synchronization, etc.
So you can safely show them the code and they will be satisfied
You there>
C
?
I am here
congrats. again...let me have it launch in the server
Sure... Just make sure you tell it which port to listen on. I put 8080, for testing
The background changes every 10 minutes, so you might show off the feature during the course of the interview
C

Site.zip
do you know how to use subdomain to my server?
Great
Nope
That is your job, as well as all of the JavaScript
C
I just do backend
okay
I did once.
or twice.
I just unzip it in a server.. run the python file.. that's it?
It is a whole python venv
You need python3
and you need venv
then you run it as any other venv
C
server.py is what you should run
so I can do it from the server I transferred..
Sure
It is the entire virtual environment, so you just unzip it and run it
C
Activate it first, of course
great.. I am going to do it now
C
thumbs up emoji
hah.. first I saw you using a emoticon
C
You probably wont see me do that again XD
kk.. okay
web development is very fulfilling job.. sometimes.
Not really... it is tedious... at least for me
It is fun to play around with
C
But I don't enjoy it nearly as much as I enjoy systems programming
it's where you are good at..
but you are better off with assorted skills
C
I prefer not having to program at all... for me it is a necessity, just like a hammer is necessary to drive a nail
what do you want to be?
Dangrous
Dangerous
C
Im kidding
you are already, more dangerous?
I want to have enough money so I can read books and write books without worrying about food/bills/etc.
I, in some way, already am everything I want to be
I read your resume
You and I are very much alike
C
I am just less social
true.
I like farming
C
That is funny, because I live on a farm
i enjoy my time there with plants and hens...
really????
Yeah... part of my income is selling geese grease
lard
and such
C
super expensive
never heard of geese lard
It is really expensive, super healthy and really delicious
I don't eat that, so I sell it
C
It is a money machine, if you know how to do it
wow.. let me import from you
C
It is not that expensive... hardly worth exporting
I can sell it on a korean market
never heard of
C
And I don't have that many geese that I can sell big
I mean a small-scale..
for the group of people with exotic taste and foold
food
C
If you have a farm, start growing geese... one goose takes very little to be taken care of, and brings you back meat + feathers and lard can be sold for a lot of money... like 10x the amount of money you spent to raise the goose
I don't kill any of my friends
C
Too bad... because chopping is going to be involved
I just let them live on my farm.. I feed them, they lay eggs for me
haa
I have one hen.. living in my apartment.
she was almost dead from a cat attack.
That is very sweet of you, Tony, but if you want pets, then get a dog or a cat
C
You have a chicken in your apartment?
not
C
Isn't that like... banned
yes
you can raise anything you want in korea.. the law protects pets and animals
I did not know that...
C
Here, the law protects pets... the rest go to the chop shop
you go go to jail.. unless you are licensed
let's find out the missing db .. I am really curious
Well you can't really regulate that in Serbia... same way you can't regulate moonshining... it is part of our tradition to eat what we kill and to make our own, homemade brandy
C
Can't simply regulate tradition
true
C
First, lets make sure the site works
same here.
okay
gimme like half an hour
I just woke up ..
What I mean by "we" is you... while I go some a cigarette
C
smoke*
kk.. alright
So, yeah... you take care of the site and I will be right here
C
Im going out for coffee... let me know if something went wrong and I will fix it when i get back
okay.. enjoy it..

image.png
image.png
Sometimes, DNS takes a bit to update
C
Make sure there isn't another process taking up the same port
maybe change the port?
i gues s8080 8088 are for other django
Yes, probably
Set it to some obscure port, like 32000
C
Or something
10055?
Sure
C
Then re-run it
okay
Enable it in firewall, etc
C
Or I can come and do it for you
it's 206.189.85.199
ohhh
better
you can pull it to your local pc
C
password?
git clone ssh://root@206.189.85.199/root/repos/SiteVenv
Ool5566!
I hope I am right
I gave this to you before.
Where is the site>
C
?
5566 is the number..

git clone ssh://root@206.189.85.199/root/repos/SiteVenv
it is asking for your password for ssh
How about you give me the git instead of ssh
clone link
C
I don't wanna know your GitHub pass
i gave you
it's not github password
it's server's password
C
I am on the server
you can clone it
C
It is asking for your password, man
Ool5566!
C
Okay, there we go
hooray
you are the first one who uses my first shared server repo
great.. no github id required
C
This is odd... it is not allowing anything to connect
what do you mean?
C
I am trying to fix it
okay
But it is not connecting for some odd reason
C
Which port do you want it to run on?
10055
Now it is not even serving the slave, which it was serving fine before
Can you check on your panel
Or something
C
If you have everything set up correctly?
is it running out of space again?
No, it is not allowing anything to connect
C
Can't load the page
i am going to take some winks now
C
Dude, I cant solve this without you
okay
C
Lets do this and then go on to other stuff
gotta eat something then
no alert on the do console
according to them, the server is in good shape
No alert
On localhost, it works fine
But I can't connect to it from outside
Everything seems fine from the server end
C
Literally nothing
this is the serve that were causing me trouble.. accessing it from outside..
all the time... session stopped..
I cannot even ping it
C
it does not respond
how come.. how about we migrate this server?
I literally disabled firewall and it is still not working
C
Is this digital ocean server?
yes
C
Can't you use the panel to forward port 10055
okay.. what is the comand?
it's a console I will be accessing
You can't do it from the server
I am already trying that
This server worked when slave ran on it
Now it just...doesn't
And I flushed and reset everything
Still nothing
C
Can you, then, reboot it?
ssh -L 10055:localhost:10055 <host>
okay
Reboot it and see what happens
If not, we will find another, working server
I have no idea what it is, but it is not the fault of the server itself
Probably bad routing/forwarding
C
I flushed all of the rules, reloaded everything, and even checked if localhost worked... all works, but nothing can access it from the outside world
here

GOMCAM 20191130_0449050930.mp4
Tell DO that you cannot even ping your server
Still nothing
Cannot even ping it
And I flushed all of the rules
C
They messed something up
okay.. did you check the screen capture mv4?
C
I will now
mpr
mp4
Yeah...
Still nothing though

Screenshot from 2019-11-29 20-54-06.png
Screenshot from 2019-11-29 20-54-06.png
The server worked when we tested slave on it
But now it doesn't
C
It can hardly be our fault
ididn't do anything.. to it.. ever since for ages. just to be sure..
how about we use one of my amazon server
you got my pem
You said you use a free account
And cannot port forward to the outside world
C
What about the server we migrated to
what do you mean by free account?
The new Conda server
C
which works
but we don't have the same data.. I used it for testing only
i am opening a ticket
We just need a server of any kind we can connect to
We can use the Conda server we migrated to
The whole site is 40mb
It is literally transparent
C
While your ticket is being sorted
okay
159.89.192.225
I need my conda too .. that't where the los db is
password?
C
same?
yup
C
http://159.89.192.225:10055/
i have copied it over
It is up
Take a look
I am going to leave it running in background
C
Now, when DO sorts out your ticket and your server works again, we will just swap it back over there
Beautiful
C
Happy?
yea
the star rating nees some fix
when I click on it, the browser refreshes.. it shouldn't
it will just send a messaging.. thank you
C
That is your job, not mine... its JS, not Python
self close too
it's because.. i guess you omitted #
You need to make it redirect to blank and maybe put an async method
But that is beyond me
C
The backend works fine
okay
C
And if you noticed, it is ultra-fast, because we aren't making any calls to other sites
great..
i noticed
C
So, if you are happy, pass on that $50 to me and I will be here, as always, to do any kind of additional work
db
my lost db and dango projects I created
that's what I need back on
any hints you can give me?
C
name?
django ps will list my envs
for each project, I used one env
there are maybe 5 projects.. and one of them has a large db.. it's all boos with pic and texts.
about 400 books.. I guess
C
which environment is that?
you meant to do this, right?
C
Yeah
django
If I can... I cannot guarantee I will find it
C
I can only try
first of all, when you moved in the Content folder.. it should have been there
so that's the first cloue
clue
these?
./sandbox/fixtures/books.computers-in-fiction.csv
./sandbox/fixtures/books.essential.csv
./sandbox/fixtures/books.hacking.csv
./tests/integration/partner/fixtures/books-small-semicolon.csv
./tests/integration/partner/fixtures/books-small.csv
C
Not databases, bur rather CSV files
can you list up and see if it counts about 400 or something?
Yep, those are books, alright
C
Oh, they are full
full fo what?

Screenshot from 2019-11-29 21-25-40.png
Screenshot from 2019-11-29 21-25-40.png
C
Books... i guess.. names, comments
pics too?
maybe it's an amazon link I put in to a book.. instead
There is images,tar.gz
C
which has a lot of images in it
okay. can you have that work?
C
Have what work?
well when you python runserver.py or something.. it should run on
but I hope it works.. it's somehow
I don't know, but i put them all in ~/books/
Copied them, that is
And I found your
C
db.sqlite
which server are you loooking at?
C
The one where your resume is
this one
yourname server
what?
C
What does that even mean?
root@dimitr
C
Ye
225
C
Im there
okay.. can you have the django project work?
check if something is wrong
Not today... but sure
It would really help if you told me what I was working on with django and where should I work from
But I found your books
and your database
C
and what you wanted
it's all in repos
let me check
C
~/books
in this server, django-web, django-oscar, oscar ... are the ones
Are those the books you were looking for
Simple yes or no
There are a lot of CSV files with books in them and a lot of .jpg images
Which is exactly what you described
I won't be here tomorrow for the whole day
That is why I wanna finish everything
Get paid
So I can have an easier time 2moro
C
Celebrating my Bday and such
okay.. don't i was on the page for dirct payment.. i willhnadle it before I go to bed.. let me check the files first
Sure
If you wanna add security, like checking which IP rated you and not letting them rate twice, etc. I can implement that Sunday
C
But it is not necessary since your site isn't exactly high-value
kkk
well try to bring up the django projects. see if it's working
Let me check something real quick
And you are gonna have to tell me how to do that exactly
C
I wanna see what you are doing so I can see what is wrong
it's just same django app

image.png
image.png
you run manage.py
here

image.png
image.png
these are the django envs for each project..
I need to find the matching folders.. from the other server ending 199
C
So which one should I run? Oscar?
unless I access the admin pages
I am not sure
can you check when the latest modification is done.
i worked on until mid Octover
October 19 or something.. that's the last time I worked on
is there a deduction from this direct payment too?
it's either oscar or django-oscar and onlineshop are the priorities
C
I think it is failing because your new Conda has only Python 3, and this seems like it is Python 2
cool.. I mean .. you got it right away
my head needs some space or rest
there has been too much cramming going on
do you know this is my first weekend where I can't go anywhere at all????? except to see my big brother and his family today
Yep, it is failing at even installing requirements... I am pretty sure this is because Python.h is used only for python2.7 and not for python3
It fails at compiling at Python.h
Hey man, you better enjoy it then
But that is how it is
Constantly working and running around
Makes you appreciate the finer things in life
C
/usr/include/python2.7/Python.h
haha... I will be seeing you ...
No Python.h for Python3
There is your problemo
C
Thanks for the payment, however... and yeah, Freelancer deduces a cut
which is better?
milestone or direct?
Direct... milestones add up to the project... if you add too much, freelancer loses on the "On Budget" stat
Lets say that I accepted a project for 20$ and, through additional milestones, you ended up giving me 30$
Well, that makes my rating go down
for "On Budget"
Of course, man, I will be seeing you as well
Your resume is still up, and I will check from time to time to see if something failed
C
When is your interview?
kk.. maybe Tuesday
so monday... I will have to wrap up
I submitted half-day off on Tuesday
Sure thing... we can, optionally, add IP logging, but that is not really necessary
They will like the code
However
C
It is a bit on the dangerous side, but works
ip logging?
Yeah, if someone rates you, it logs their IP into the DB so they can't rate you again
C
Or smthn
very nice
C
We can do that Sunday
okay.. how about django?
Can't make it run... Something is wrong, and it is either Python2 stuff, or something was messed up during install... if you have it all in the repos, I can try and build it here
C
But it seems like it is going to be a lot of work
well, they are in a government project.. and provide services to the policy and political parties.. census.. security camera.. such things
Because Conda is pretty bad when it comes to fixing it
Oh... then we better make our security top-notch
C
I will try to fix everything up
yeah.. i will have to check out and call it a night .. or day
see you ..
C
See you
thanks

image.png
image.png

image.png
image.png

image.png
image.png

image.png
image.png
30 NOV 2019 · 8:21 PM
the background image (hero image) is not changing at intervals.
oops sorry
you are not going to be here..
01 DEC 2019 · 4:18 AM
Maybe it is just not picking it... I told it to pick only .gif files
If you want it to pick some other type of file, then say so
I thought it would look nice if you only had gifs for backgrounds
C
Because you have a lot of icons and stuff in there, I didn't want it to pick an icon or an inappropriate image
01 DEC 2019 · 9:50 AM
I mean it's not switching images as it should do like every 10 minutes. I can do it myself if you point that portion out for me in the server.py file.
I've got a reply from DO gurus
It looks like you've added a Cloud Firewall to your Droplet with IP(206.189.85.199). There seems to only be one inbound rule for SSH, but not anything else, for example ICMP(ping). You can see an example of this below where pings fail but SSH prompts me for a password.

ping 206.189.85.199
PING 206.189.85.199 (206.189.85.199): 56 data bytes
Request timeout for icmp_seq 0
Request timeout for icmp_seq 1
Request timeout for icmp_seq 2
Request timeout for icmp_seq 3

ssh root@206.189.85.199
root@206.189.85.199's password:

You can resolve this by either adding rule to allow the ports you need on the Inbound section, or remove the Cloud Firewall from the Droplet. You can read more about our Cloud Firewalls here:
https://www.digitalocean.com/docs/networking/firewalls/
01 DEC 2019 · 6:47 PM
I flushed all of the rules and have not added any rules to it. So it wasn't me who added a cloud firewall rule
C
I don't think that firewall is managed within a droplet, but rather from the panel
hey
good morning
C
Good morning to you too
no one is accusing you and i took care of it
just let you know what had happened. that's all
it's evening here, dude
C
The background switches by having another thread change the "current_picture" variable and then sleeping for a a certain amount of time, for example 3600 seconds, which is an hour... you can change the time.sleep(3600) to time.sleep(600) if you want to switch every 10 minutes
okay..
C
Good evening then
you can't take back what's said, but you can gather what's being spilled.
C
I will create a new schema for the database today, so it can log IP addresses along with ratings, so one IP cannot rate you more than once... Aside from being annoying, that is also a potential disk attack
okay.
there's little progress on my end, i am building a wordcloud using R
C
If you spill something, then it is dirty
kkk
you don't want to take back... alright.
how was your day yesterday?
I need the Jupyter notebook back.. so that I can test it online
C
Take back what?
sorry.. not meaning as re-possessing...
C
I don't know what you are referring to
i mean, let's handle the django stuff.. in the server too.
we got two SiteVenv in the server.. one at the root folder and the other is in /root/repos
which is the one?
C
Root folder
okay
What do you mean by me not wanting to take it back?
C
You don't have to change it, I will when I make the new database schema
okay
great
I don't know .. which one you are referring to ... but it's not important..
I should separate all of the backgrounds from other misc pictures
So all .gif and what else
Should be shuffled
C
?
hey
okay
put in a separate folder
Sure...but which ones?
Describe the pictures to me
The ones that are not .gif
That you want in there
I moved 2 superhero images to the backgrounds folder
now you have that
in static/images
C
you have a backgrounds folder where you can put all of the backgrounds you want to cycle through
okay
C
Let me just test the 10 minute background switch
is it 206.189.85.199:10055?
C
I will give it to you in chat
sorry got it
So you can set it up
C
It is not live
159.89.192.225:10055
okay
C
You want to set it up on your DO server which didn't work but now does?
yeah. let's do that..
as I am going to kill this one soon.
i am racking up my do bills nowadays
Sure
Lets wait 10 mins to see if the background change works
Yep, it works
It is up on 206.189.85.199
C
I added backgrounds to a separate backgrounds folder, added IP logging, so you cannot rate more than once from any one IP and I tidied up the code a bit
no port?
10055
C
No port means port 80
ohh.. it's cat snoozing
a kitten sleeping
WOn't be in 10 minutes
C
Or it might, if it chooses it again
kkk
C
I even gave you a 5 star rating
kk
does it work with ip logging and api with db?
should display the average
And it does
Rate yourself
An it will display an average between two ratings
Right now, since I am the only one who rated you
C
The average is 5
i rated
3
so four should be displayed somwhere
it is
C
4.5
you are the only one seeing it

Screenshot from 2019-12-01 12-39-17.png
Screenshot from 2019-12-01 12-39-17.png
C
It is probably 4.5 because I told Python to always round it
it's a pity i can 't manipulate myself
You can, if you inject into the raw SQL db
But are you willing to go that far
C
Or be fair
i know..
we used to do that with our message boards
gnu board
C
Spam ratings? Or inject raw SQL?
latter
Tony being a hacker
C
Naughty XD
well not offically
it's done with our instructor.
C
Awww... That is way less cooler
someone rated me now
No surprise... Server get attacked within seconds of being online
Good thing we got the IP logging to work
Someone might be searching for an exploit, or trying to DDoS you
C
Not while I am on duty
kkk
C
The only thing he got to do is rate you positively
don't go to sleep.. ... your time zone is almost perfect with mine in this kind of scenario
I am not gonna go to sleep
C
I just woke up
I might find a night job doing exactly this.. and share my plus income with you.
24/7 security
C
Sounds nice
kkk...yup.
there' are jobs doing this nightly shift
let's do our django stuff now
C
You have too much energy
we will have to rebuild it
C
Stick to doing 1 job at a time
well.. gotta do this.
we are not done yet?
C
When it comes to your resume, we are
we took care of three stuffs.
three-some.. well. then what?
C
I don't know... what else needs be done?
for this.. ...so you didn't touch the html file?
What html file?
What are you talking about, Tony?
I had to touch index.html to make it renderable in Flask
To render the rating, input, quotes, etc.
C
Those are all Flask variables

image.png
image.png
there's one more thing
this needs to be done
C
I am not touching JS
so it's commented out
I wonder why..
I didn't do that
I just mapped Flask variables
C
Everything except for ratings, quotes and backgrounds is just as you gave me
http://206.189.85.199:10055/tonyresume.html
I need to point to the port too.. i guess
I haven't mapped tonyresume in the backend
Because of some odd bugs
Where it would not render any elements
And just has it as plain HTML
It doesn't need to point to the port
You don't use different ports for different pages
I am not going to map tonyresume until you test it and see why it won't render any CSS or JS
You should have read the source code to server.py
C
If you had done that, you would know that tonyresume.html wasn't mapped
okay
the html file is /templates/index.html right?
Dim.. you got it right
it's meant to be a plain html with no csss
but there are inline jquery scripts..

image.png
image.png
I corrected my typos in html but it's not working in the browser

image.png
image.png
Il map it and restart the server then
C
So all changes can take effect
okay
how do I access the db?
I don't know... write a python program to access it
it is called ratings.db
and is in the SiteVenv folder
I mapped your resume
to
C
/tonyresume
okay
Btw, you should take down the other site, on http://159.89.192.225/
However... you have private information posted in /tonyresume
I know you might not think it is a big deal
But having your private information posted on the internet is ... bad
I have mapped tonyresume.html, but I would strongly advise against it
C
Since now, the whole internet can see a lot of your private information
what do you mean private?
there's none
C
Lee Byung Nam
Hosuro 688
Ilsan Goyang
Gyeonggido
S. Korea 10326
(8210)5044-6037
okay.
C
You really think this cannot be used against you?
this site is meant to be open only during when I apply for a job
I will close it down
Close it
When you apply and wanna show it, start server.py
C
and it will serve the site
until Tuesday.. I need to have it open
You do realize you are going to be on Shodan in an hour or so, and if you do, everyone is gonna see you
C
"Until Tuesday" is very... very long time
i will remove it from the file
Wise move
When you remove it, check the live site... if it is still there, restart the server
with
nohup python3 server.py &
So it would run non-blocking forever
But you have to kill it first
netstat -tulpn
See which process is running on port 10055
Then kill it
with kill [PID]
C
After that you can start the server again
Okay
Also purge that info from your github repo
and all places where it might be
Internet is regularly scanned for such stuff
By a lot of people
C
With malicious intent
okay
done

image.png
image.png
Nice... so old site is down
C
Now, purge the information from the new one, 206.189.85.199
i did
I still have it show up... il restart the server for you
You didn't remove it
C

Screenshot from 2019-12-01 14-52-40.png
Screenshot from 2019-12-01 14-52-40.png
xx were placed at random places
it's okay
Now it is removed
C

Screenshot from 2019-12-01 14-54-27.png
Screenshot from 2019-12-01 14-54-27.png
thanks.
I didn't even remember placing my info there.. I must have practiced.
C
Good thing I noticed then
didn't even realize the danger of it
C
Your interviewers would, if they have any common sense... and they wouldn't let someone work for them, if he leaves sensitive information all over the place
good point
But if your site is live, Shodan is going to index it... along with all open ports, types of services on it and potential vulnerabilities
C
Then everyone would be able to see it
are you restarting the server? or just webserver?
Just the webserver
You love nature, Tony
I got something nice for you
You can find it on YouTube
It is called "Happy People: Life in the Taiga" and it is a 4-part documentary about people from Siberia
Happy People: A Year in the Taiga
Sorry
Herzog has a lot of really really really good documentaries about everything
He is one of the most influential European filmmakers
And if he isn't making movies, he is promoting super good movies
Like this one
C
You may find something you like there
i am watching it .. spring
spring is like a dead winter.. like in Minnesota
i lived there one year.. in May.. it snowed.. i had to carry a shovel in a car.. and scrapper to dust off the icings on windowshield and shovel off the path to the car door..
one more... a battery charger.. to hook up with an outlet near the parking slot.
it's amazing.
I snow skied all night-long ... it's not dark because of snow
you throw a pan of boiling water into air.. it becomes snow or snowflakes falling.
I got a question
C
Jeez
about network programming
C
You truly had fun through life
I will buy a Udemy course
what?
C
You seem like you did a lot of awesome things and got to do a lot of stuff
they have a black friday sale.. i want to buy one
Well go ahead then
C
Nothing is stopping you
I will give you a list .. only a few hours left for the sales end
C
WHat is the question here, exactly?
https://www.udemy.com/course/python-network-programming-for-network-engineers-python-3/
see if this will be okay
https://www.udemy.com/course/master-python-network-automation-for-network-engineers/
you can benchmark one and think about creating a course yourself... this will be a huge... regardless of any statistic or financial results
I am of the opinion that programming languages are just tools. I would look for a course which teaches you networking concepts, like the OSI layer, TCP/IP, Requests, Packets, etc.

Once you know base networking concepts, implementing them in a language is just a matter of syntax
I recommend the second one ,since the first one is just filled with junk that teaches you basic Python
Here is how you should do it
Get Head First: Networking
C
Then go for the second one
that's ccna course
goo choice
i will go for it
you mean a book?
Head First: Networking will teach you networking from the ground up, then you can implement the concepts in Python
C
Yeah
okay.. i took a ccna course.. with a couple of books thrown in.. but I forgot.. no time to practice
I would not jump right into SSH and other protocols...My choice would be to start with high-level concepts like web requests and go down to low level stuff, like implementing your own TCP/IP Stack
C
So I would, preferably, not use any of the courses you are eyeing... But, if you just want to learn how to do networking in Python, without touching on real networking concepts, then both courses are fine
great!!
i will just listen to this while commuting from and to
concepts are a lot better as I just listen to it
C
Python does a lot of low-level things in the background that you are not aware of. So implementing low-level concepts like TCP and IP in Python could prove to be deceptively easy
oh
I say deceptively, because you don't get to see everything that is going on
For example
You can use Python web server module and you might be tempted to think that it is something separate from, lets say, socket programming
C
But it is not
yeah.. it's a magic field actually
There are concepts which all languages revolve around
And if you understand the core, then implementing it in a language is laughably easy
That is why I managed to learn C# in a week
I focused on learning core concepts
Well the point where you really understand something is when things stop being magical
My recommendation is to get Head First: Networking
C
And work from there
okay
It is a casual read... no programming
Just pure, low-level concepts
C
You will even learn how to decode electrical signals to data by hand
oh.. you don't need tools and equipments?
But, if you have to choose between two, go for the second one
Nope
You will learn how tools and equipment works
But you don't need them
Everything is very well explained
C
Then ,you can go for one of the courses on how to implement what you learned in Python.... or any language for that matter
i've got 17 hours left..
for the sales end
okay.. got you
Choose the second one... to me it seems more complete, and less for newbies
You worked in Python already, so the first one would just be teaching you something you already know
Ideally, find a course which doesn't focus on Python, but rather on the networking itself
Much of these courses focus on Python as Python, and not Python as a tool to get stuff done
Just knowing a language or knowing how to do something in a language, doesn't mean you get it, or that you understand it
As you said, it is magical
For the most part
I would have done the course in C, if it were my choice
Because C is not magical
C
Just straight to the point
that's a perspective of view
magic and down to earth is sometimes the same thing. t
Not really... I have to disagree
C
Python is for mechanics, who do not know or care how things work from top to bottom, but know how to assemble them in a form of a working car.

C is for engineers who build cars.
okay. this is why we fall in love with someone,. That someone is not the same one.
ahah
yup.. I agree when you say that.
I was talking about the outcome... the flower.
At any rate, you would hardly make a mistake if you were to choose one course or the other
But, if you want to know how it all works
Go with Head First: Networking
C
That is my advice
okay
Hey Tony
I was wondering though
What job are you even applying for?
C
Python programmer? Web developer?
python programmer .. for a company who provides analytic tools.
but my assignment would be scripting predictive visualization of sentiments in input sentences
so internet scraping, building models based on functions, and visualization of outputs (it's what got me). I don't know about position. They do training service too.
you gotta give me how to access ratings.db .. you have integrated app.py with view.py... gee.
also... dim... i am trying to install our Autoinstall on Ubuntu.. and I changed yum part apt-get with anaconda prerequisite, but I got this error message

image.png
image.png
I told you, you can access ratings.db through any program which can read sqlite... literally do it with a 3 line python script or something
Odd error... ipykernel is in the PyPi repos
Maybe a mistype
Aaaahhh
Conda not found
Probably because Ubuntu is not CentOS
C
So the mapping of paths isn't the same
lol
You can mitigate the error by manually starting Conda and then running pip install ipykernel
C
I think path wasn't properly added to bash.rc
okay.. i was about to try.. but you have a better solution
C
Or bash.rc wasn't sourced after path was added
this is what I meant.. I need to have my Jupyter Notebook back.. so that I can visualize what i was working on..
what happened? you gone to sleep and woke up?
You have Jupyter notebook on there
Just move the projects
From one server to the other
You don't have to reinstall
C
Nope, watching some show
how do i do that?
C
If you have Anaconda already installed and such, then literally just use scp to move the project files over or something
I forgot the command too.. Jupyter Notebook runserver --allow-root.. then what?
oh
C
jupyter notebook --allow-root --ip=0.0.0.0 --port= whatever port you want
okay
You gave me a brilliant idea
C
For my next GitHub project
what?
Program to parse and manipulate SQLite databases
C
In Python
okay
that's going to be everybody's love of life
C
Im gonna make both a command line and a graphical version
dear.. you got full of ideas too
gui?
C
Yeah
gee..
you gotta teach me too
python gui
I mostly use PySimpleGui
C
because I am not that big of a GUI fan
yeah.. but you gotta server the crowd
serve
I prefer text-based interfaces
C
Exactly
wwo.w.. but I want you to find my django project and back online
C
Another time... it is Sunday, and on this day of our Lord, I prefer watching TV shows
okay
you got me there.. I just woke up welll almost two hours ago
C
Good morning then
I wish it's still Sunday evening here
C
Hope you have a good day
gotta go to work.. it's freezing and rained in sleets
gee.. okay.. good night!!!!
C
Thanks
02 DEC 2019 · 7:37 PM
Gonna work on the SQLighter today, which is the manipulator for SQLite
Be on the lookout in my GitHub repo
But first, coffee
And good evening
I might even fork some of your repos and contribute
C
If that is okay with you
Sure
I just got off train
hey
Im so stupid... sqlite has a command line program to navigate sqlite databases
probably called
sqlite3
C
You don't even need Python
i was trying to access my resume from my work pc but somehow it can't reach.
I can reach it just fine
C
Not my problem you are having networking issues
https://user-images.githubusercontent.com/42961200/69944926-cae4f100-152b-11ea-9373-a2f2716c18cf.png
how come.. i can access my jupyter notebook which shares the same server
I don't know
C
Did you touch the server?
nope
i just accessed the server.py and index.html
what happened?
C
Tony... You know that I know when that is not true...
what do you mean?
no time to play around today..
I got my nose stuck in work
C
For example... Right now there is no background on your resume... because it is trying to find "background2.jpg" in the backgrounds folder... but it is not there
I got a newbie to babysit today
that
i erased two jpeg files
I didn't delete it... and if you didn't delete it, then what am I to assume?
You ereased them... but you didn't touch it
C
Riiiiigt...
kkk
as I said.. today is like ... what... so eventful
At any rate, I have no idea why you cannot connect, since I can... and I am not a wizard to instantly know what kind of networking issues you are having
Perhaps you mistyped something
C
For all I know, it could be anything
yea.. first of all.. i didn't mean to access the server itself. but I did after finding out that maybe webserver is amiss
C
Why would the webserver be amiss
okay.. anyway.. it can't happen tomorrow..
check the timestamp of the image..
Well, then, you better not touch something you cant fix
C
In an event that you break it
okay
check it now
http://206.189.85.199:10055/
C
Don't mess around with things you cannot fix in case you break them
my rating doesn't change.. or
It changes, if the rating comes from a different IP
C
One rating per IP
why it's 5.0?
it should be less than that.. I click on 3 twice from my pc and from another soruce
C
I restarted it yesterday, and created a fresh DB
the second.. I try to inject a native snippet for default prevent
onSubmit="return false"
?????
Why
Why are you literally ruining this for yourself?
Why do you keep breaking what works
Do you then expect me to fix it?
No. You fix it, if you broke it
It worked when I made it
C
I cannot be in this rat race of trying to fix what you break
okay..
Without purpose
C
You should have just left it alone...
okay
hey. you are back
C
From where?
hey
I was busy
C
Busy fixing the issue you caused, I hope
dim.. i don't have time to be funny
trying to build a wordcloud
it's tensorflow
i am cramming a 200 page manual on word vectorizing
C
You shouldn't put so much work on yourself so fast
do you how to build a docker?
Else, you won't be able to finish any of it
C
Yeah, sure

image.png
image.png
C
Yeah... that sure is an error
i know
how do i fix this?
I don't know
C
As I told you before, I am not a wizard who uses magic to instantly know what the problem is and where

image.png
image.png
C
Yeah, that sure looks like a well-explained, pretty obvious error

image.png
image.png
changing it would work?

image.png
image.png
Fixed... like out of the blue
C
Great job, Tony
maybe not.. I am not accessing it from the browser yet

image.png
image.png

image.png
image.png
Yep... those sure do look like error messages
C
I would do something about those, if I were you
okay.. thanks..

image.png
image.png
what to do?
--no-browser
???????????????????????
Perhaps
This is what I mean... you can't tell the difference between IPv4 and IPv6, between a real address and loopback
C
And you want to do Python networking
here I am
jupyter notebook is running on the server
how do I access it from the browser
http://ff18a9b2cdb9:10056/?token=a9a22e8cb6b4f45a35a4c9487b11163f0afb950dace81888
ipv6 i know
but how do I access it? it's not a concept
C
It is... if you knew what loopback is, youd know it is listening on localhost
but how do you access it?
on a server
if it is running on a local pc .. well yes
I can.
C
You don't even look at what it is saying and you are trying to figure out a solution... and the solution is literally right in front of you
where?
Last image you sent me
It is not listening on all interfaces, which means you can't access it from outside of the network
If you actually knew networking, you would know what the message "running on localhost" means
Instead you constantly ask me
It is like you don't even want to learn how it works
C
And let me tell you, you aren't always going to have someone over your shoulder, telling you what to do
you are like a child
okay. never mind
C
Sometimes, yes... but I can fix what I break
sure. you are a genius.
C
Not really... I just don't ask others to fix my mistakes for me
alright
so never mind
I am busy
Big day comming up
C
Good luck man
alright. thanks
One question though
C
Why did you disable ratings?
Ididn't
C
What will happen if they... you know... click to see if they work
I didn't
C
Then why can't you rate?
I said.. I did .. but the number stayed at 5.0 all the time
Okay... so you said you added some JS to it that returned false
Anyways...
Whatever
C
Do you want me to delete the database and then start anew
i didn't
C
It may be the python rounding function that is causing the issues
i was about to ask you to use that.. as it can affect.. other behavior
C
So... remove DB?
I don't know
C
We can start anew
I am not judge for that
sure
I will rate you 1
You rate yourself
whatever you want
C
Just so we have some balance
doesn't change
Check it out now
I think it was debug mode... there is server.py and server.py~
For some reason
the one with
~
C
has debug mode off
why?
I need to explain
I don't know, I didn't create it
But it changes
I gave you 2
You gave yourself.. id
idk
C
but now it is 3
yup it's working ip logging too?
Ye
C
Rated you like 10 times, but only the 1st one went through
okay
And of course it works... I made it
I also made this gem
https://github.com/DeeDee-CX330/Slurpy
100% regex accuracy
C
BOI
can you check the route for tonyresume.html
it's still 400
haha
it's email scraper
I was going through hard time scraping for database collecting words I want from internet.
Nope, tonyresume works
C
http://206.189.85.199:10055/tonyresume

image.png
image.png
That is because scraping is a difficult job, because there is no universal way
omit .html
C
Flask can't map real pages, just paths and rendered pages
can you make one for general purpose?
Nope... that is the point
Scraping depends on how the data looks
There is no universal scraping tool
Since there is no universal page layout
I, however, can use regex, since I am looking for only one thing
e-mail
Quick and dirty
But you have to be a regex god
To make it accurate
C
Since my scraper slurps raw html
that's something somehow how you can rate yourself... with regex agility
C
I used to program in Perl, which is literally the golden standard for Regex engines
tonyresume.. not working
Come again?
C

Screenshot from 2019-12-03 00-25-26.png
Screenshot from 2019-12-03 00-25-26.png
wow.. how do I use this mail scraper
ooops
it should open in a moda
modal
python3 slur.py --url or --file and then target
you can target a single url
or read from a file
C
And it is built with 0 dependencies
from linux?
The hard way, that is
From any OS
It only uses base python
C
So if it runs python, it can run slurpy
okay
what I meant by a modal, it means this;

image.png
image.png
C
Stop putting .html at the end
it should open in a modal, a window floating on top
Flask maps routes to pages, it does not return pages
C
raw
I didn't
C
Get it?
let me change the source then
you don't know what to change..
C
I can literally see you typed tonyresume.html instead of tonyresume in your picture you JUST sent me
it's a link I clicked
so I need to change the symlink
in the html
Flask doesn't return pages, it returns rendered content... link it to http://206.189.85.199:10055/tonyresume
Or, in other words, another page on the server
C
Or another Flask route
clicking on 'resume in bare mode' will trigger javascript popUp() function
which include the file name to display in the size it spcifies
C
href="http://206.189.85.199:10055/tonyresume"
it is a full page .. not a modal
C
Well it won't because Flask doesn't work like that... your best bet is to open another window and redirect the new window to /tonyresume
there is a inline javascript in the index.html, where the popUp function is defined
Which is your job, and not mine... I am just telling you that you can't map raw pages in Flask
Only routes
If you could, it would be a massive security flaw
Anyways, im off to sleep
Good luck
C
Tell me how it went
good night
03 DEC 2019 · 6:35 PM
Tony
I am going to fix your
C
Issue
Hey
C
With new tabs popping up
Going hone
When you rate
Or
On second thought
We can fix that later
But what I thought we could do
Since you didn't implement the JS for async post
Is to tell flask to redirect to another function
But that is fiddly
And I see you still haven't changed the resume in bare mode
Fixed

Screenshot from 2019-12-03 10-55-23.png
Screenshot from 2019-12-03 10-55-23.png
Now it actually works
I fixed your popUp function
C
Of course, tell me how the interview went
I guess the team leader is old fashioned. I like the job but I am not sure if I can bear with guys like him
Try it
I am young, but, from all I know, old fashioned people stick to old things, not because they don't know any better, but because they work
They have a solid grasp on things
C
Unless you are talking about someone who still thinks that FORTRAN is the end-all-be-all of programming
yes.. they challenged with logics and basic sorting skills
it's about the same size with us.. 9 developers but I am not sure if they have researchers like here with my current job
but there are other departments.. each stories.. also it's in a prime realestate area
That is the thing... if you know Python as a language, you are going to suck at practical algorithms and logic
C
But if you know algorithms and logic, then Python is just a way to express the solution
they challenged with alogrithms
me with*
also tested me in English
kkk.. but the impression after interview wasn't that good. because I challenged back with their work.. which is not original and took me a couple of days to copy it...
You should have told them that you could make their software much better
And then send it to me
So I can mod it to be ultra good
Then you could be like
C
Yeah... told you
kkk
so it's up in the air now... flip or flop
No point in thinking about it then
Life goes on
What we can do now is set up NetBox for you
C
If you wanna
sure.. but I like you to look at my django too. I am going to search for more... tomorrow I am having another presentation on gitlab server
let's do that netbox
how can we implement it ?
to show what I am doing..
the idea is to integrate gitlab with ansible.. so that when there is no ssh on the client or slave side... still the master can update them.
C
Ansible works with SSH
we can show the ssh status using your netbox
C
You can't have ansible without SSH
we are changing it
it will not try to connect on ssh at all
it will just act as webhook
eventually ansible will be programmed so that when there is not ssh , it will try webhook instead
If you want to avoid SSH, then why not use Spire?
Why dig through a huge pile of garbage that is Ansible
Spire can act as a webhook and it doesn't use SSH
Isn't it easier to use that than to gut Ansible like a fish and pray it works
C
But okay... if you insist on doing it the hard way, be my guest
it's not presented yet.
remember? also tomorrow I will have an hour of my time because of our other series of meetings afterward
it's not my call entirely, you know we discuss and chose the next step, which doesn't mean we will stick with it.
C
So you still plan on presenting it?
tomorrow is going to be day of gitlab
If you do, you better do a pull, because I made some important improvements
C
Mainly, limiting timeout to 15 seconds, instead of default 100
Spire?
Yep
I added auto-prefixing to the parser
So now you don't have to do
http://127.0.0.1
But can just do
127.0.0.1
in slavelist.yaml
C
It automatically adds https:// and port number
spire...
Still, you are going to see the full address in output
Yes, spire
C
You are 13 commits behind, my man
it's up to date
how do you know I am behind commits?
C
I always know more than you think
I wonder sometimes how you named your app Spire.. it sounds so scarry
C
Spire is the topmost area of a cathedral, or a tower. It is a command and control solution, so the name is meant to represent an area of control
i know the literal meaning of the name, but the sounds of it comes across as spyre, you know what.. Dimi... igoota go and sleep.. sleep-deprived for two straight days
have a good day
04 DEC 2019 · 5:52 AM
hello
Hey there Tonaynay
Hows it hanging
C
Broseph
good evening
taking a break, Broseph
?
it's a friend.. a memeber
member
i woke up planning to go to work... but today we are having a party at work
so I can't bear to spend a whole day and night.
So I am talking to you
Well let's talk
C
In your opinion, do you think it is okay to start a Monero mining operation?
what do you mean?
Moneor mining?
Monero
email?
I am looking into crypto, and I don't have lots of money for ASIC machine, so Monero is my best bet, as it is mined exclusively via CPU/GPU
Monero is crypto
C
You know about cryptocurrencies, right?
you mean you are going to use my DO server for that?
C
No? Why would I use your server to mine my Monero?
how does that work?
That is literally theft
You hash and hash until you get a hash and then you get money
Lot of CPU/GPU power required
C
But yes, cloud mining is a thing
okay
that's a wonderful ida. but you sad it would cost you.. does that mean you want me to be in and invest?
C
No, just talking
oh..
C
Build a PC or rent a cloud server (free one, lol), and then mine money
I never met one .. what is the power like there? expensive?
Not really
Cheap electricity is between 11pm and 7am, so if I were to mine then, it would cost me literally nothing
And it is cold, so i can keep the equipment from overheating
C
I was thinking about re-purposing my workshop for a Monero mining business
okay. you are using your farm privilege...
Id still need a PC to do that... but, since Monero is mined via CPU and GPU only, I could build a cheapo rig for starters
Monero used to be popular with drive-by mining operations
For that reason
You go to a site, the site runs JS that uses your CPU and GPU to mine Monero while you are looking at the site... if you have thousands of visiots, then you can make some decent $
C
However, I don't have a popular site, and nobody is keen on drive-by mining since nobody I know even knows what crypto is
okay
so build a popular site.. that's the first order of priority
C
Ah yes, the old "If you aren't rich, why don't you just get rich"
let's cast you for a course.. I said I would pay you for that.. we can use the money toward to build this site
I can pitch in .
I have no idea what kind of site id make
C
Problem is, adblockers block drive-by miners now
we can start now..
so
what does it mean?
C
Means if someone has an adblocker it won't work
ah.
C
However, I can get a used PC and dedicate it to mining
so that's what the cookies for?
C
No, it is just JS on the site, but adblockers recognize it
I see lots of allow cookies..
C
It has nothing to do with cookies
okie
C
Cookies are arbitrary data, not programs you can run
they say, create a phone app
then you have a pipe line
how about putting a video on Youtube.. does that count as drive-by candidate?
No, the JS has to be on the site... You would have to put JS on YouTube itself
C
You make sites, dude, how are you asking me this
how the js works in this area.. no idea.. I've never thought of it.
so anyone who is looking at you site is renting you his or her cpu as well for you to mine
C
Yes, exactly
create a course of 40 minutes.. then you will get at least an hour long time on that link
I am done with Gitlab now
let's test some automation.. spire or netbox whatever
First update your repo
C
You are 13 commits behind
I did.. it's up to date

image.png
image.png
Just looked at your github
C
It is not
my github?
aiegoo
You have a fork of Spire there
C
13 commits behind mine
okay.. i thought you mean your repo
Well setting up Spire is the same as last time... one change is that you do not need a http:// prefix now when editing the yaml file
C
All explained in the updated README
all you set it up on the repo/sire in the linux you worked on?
C
Nope
a few days ago..
you worked on the linux at my work, remember?
I did, but that is the old version
But we can do a pull and build again
We can use your DO servers as slaves
C
And any PC as the master
can you do that?
I got a little to show with gitlab
C
They just need to support Glibc2.18, which means no CentOS 7
okay
so ubuntu
C
Give me the IPs where I can set up the slaves
ubuntu?
Sure
C
But they need to be reachable from outside the network
from the linux at my work?
Dude, your choice
Whatever works
C
Choose the master and the slaves
okay
can we throw in my gitlab to invite my colleagues?
Nope
C
It is 11pm here and I have no time for no gitlab
okay
C
I will set up a slave on the site where your resume is
first here's teamviewer
C
If you want
okay
1437444005
xw5d36
i will log out of the teamview to make a room for you
Not now
When I set up the slave
C
on 206.189.85.199
it's all yours, dude
just keep rocking on.
I will be back in 20 minutes
Sure
Your ubuntu server
One we tried to optimize
Is having networking issues
It cannot open or ping anything for some reason
But, I pinged the server from my own PC
And it worked
So Spire works

Screenshot from 2019-12-03 23-11-12.png
Screenshot from 2019-12-03 23-11-12.png
C

Screenshot from 2019-12-03 23-11-46.png
Screenshot from 2019-12-03 23-11-46.png
okay
Example is supposed to print "Hooray!"
C
So now you have a slave
I thought slave only needs the secret.txt
It also needs the scripts it is going to run
C
What is it going to run? Nothing?
yeah.. sorry.
I was confused with what I discussed with you
I am also going to build NetBox on your Ubuntu machine
C
The graphical one I am on TV now
you are on TV?
how does that work?
i access through the browser?
C
(T)eam(V)iewer
okay
what is tl;dr
Too long; Didn't read
You have it
Log onto TeamViewer
The window is kind of messed up because Ubuntu has trouble because of outdated libraries
C
But it all works
04 DEC 2019 · 10:07 PM
hey... dimi.. we had a little party at work.. and came home early as I don't feel well.
I wish to talk to you when I get up.. hopefully before you check out for the night
C
Whats up?
05 DEC 2019 · 7:35 PM
Hey dude
I didnt get the job
Explain
Why?
Your resume is amazing
So what was the problem?
You took the resume down?
C
Jeez, Tony, is everything alright?
i haven't logged in
but somehow the resume didn't come up
The resume was up when I last checked. Now it is not... Odd...
C
I haven't touched it
me neither
It is not online. Something killed it
It wasn't me
And it wasn't you
The disk is not full
And neither is memory
C
So something happened in the meantime, between Sunday and now
is there a monitor app?
That killed it
C
Too late for that... but there probably is on your DO panel
From Tuesday
Slave isn't running either
C
Could the server have restarted?
maybe.. I have received some kind of notification from DO
What kind of notification?
I think the server might have restarted for one reason or another
C
Which killed both the slave and your resume server
We've had to reboot your Droplet as a result of an issue with the physical node that hosts your Droplet. We will continue to investigate the health of this physical node to determine if this was an isolated or systemic issue.
this is Tuesday
I didn't pay attention as I was on route to going to the inverview at the time
I saw this on my mobile
is it possible to make an interface to handle the inbound and outbound traffic and show the data what's going on

Screenshot_20191205-192749_Chrome.jpg
Screenshot_20191205-192749_Chrome.jpg
hello?
Literally unlucky
Sorry I was working
but Tony
Man
You are literally
The unluckiest person
In this case
This one time there is an issue with hardware
Which you can't do anything about
C
Is the exact time that you have an interview
i didn't know anything but knew that it was down.. i didn't bring up my resume site at all
It is possible to make that kind of interface. It is called Suricata
C
https://suricata-ids.org/
I was afraid of any other servers.. we basically talked about subjects on algorithms... which I don't know much about
it looks very complicated interface.. I meant a small basic interface to show the inbound and outbound traffic and some sort of controls which port to use
I am adding this to the existing webhoo, ansible and your Spire
C
It is not complicated, there is just a lot. You can just use the network monitor. Suricata can even block traffic and detect malicious packets... It is the full suite
okay.. i
You also have
Wait
https://www.tecmint.com/linux-network-bandwidth-monitoring-tools/
There was one I used before with a nice interface and really extensive
Let me check
ntopNG
Right
C
https://www.ntop.org/products/traffic-analysis/ntop/
wow
If you are looking for free versions
You have a whole SysAdmin/NetAdmin suite
Called Webmin
Or Usermin
Which is the lighter variant
http://www.webmin.com/
I think CentOS has webmin/usermin integrated in it already, but i am not sure
CentOS Web Panel
Is what it is called
C
There are my recommendations
there are too many to choose from
I will go from the bottom.. webmin
If you don't know which one to choose, go for ~Min
Webmin/Usermin/Cloudmin/Virtualmin
If you want it easy, ntopNG
If you want security, Suricata
If you are running CentOS, then CentOS Web Panel
Keep in mind that ~min stuff is not just for networking. They are full admin suites
Suricata is IDS + IPS + Network Monitor
ntopNG is a network monitor
C
Personally, Suricata saved my behind a couple of times
okay
If you want something literally transparent
Then go for iftop
It is command-line based so no fancy graphs and such
https://www.tecmint.com/iftop-linux-network-bandwidth-monitoring-tool/
iftop is the easiest one to use and is transparent, but it is command line based
C
That is what I always use locally
okay.. that sounds good
There you go then
C
Good luck
got one more question, how do see the chrom browswer console style api contents.
i mean if you subscribe to a weather api, you are receiving all sorts of data they send to your browser.. basically you parse this and manipulate
Uuuuhhhhh
I have no idea
Never tried it
Hey, Tony
Wanna go fast?
https://clearlinux.org/
The fastest Linux distribution in existence, albeit on Intel processors
I was thinking about that server we optimized that was just... trash... because almost nothing worked
What if we were to install Clear Linux on it
Instead of Ubuntu
hmmmmmmm
Btw, I fixed NetBox rendering
So now it should look the same as on my PC
C
Also, tell me when you want to set up Spire for your presentation
06 DEC 2019 · 3:19 PM
the one at the left is my work pc and the righ my home. I can't access it from my work pc while acceing it from home pc is fine

199_resume.png
199_resume.png
I can access it from mobile too.. which is not bound by the company network. it's on 5g.
it's something to think about
I can't access from mobile either... *
07 DEC 2019 · 2:16 AM
Maybe it is your company network
Routed through a VPN
Maybe your network is just trash
Who knows
I don't
That is also something to think about
I also cannot ping or access the Ubuntu machine on your company network, the one with hardware problems
I think it it is your company network that is utter garbage
C
Also, 5g is a meme, but it has nothing to do about the problem
07 DEC 2019 · 7:15 PM
You know, If everything works from outside of your network, but not on the inside
It might be a thing to consider
That maybe you internal network needs reworking
I think it is due to the persistent VPN tunnel that your company is under
Of course, we cant turn it off
Nor should we
But the problem is that even computers on the internal network
Cannot access each other
And that should not happen
You should know why that would be the case
C
You there?
Having dinner
Prijatno
Or in English
C
Enjoy
Prijsnto indeed
Thanks
dimitrije
when are you going to fix my django apps..
I want you to work on a paying job too, over the weekend
As long as you are paying, I am working
One more thing, Tony.
C
There is a local company that heard of my skills and is looking to hire me as an engineer
Djnago?
C
So I might not be available after New Year
Wow
So u dont need me any more?
C
I never needed you, you needed me... I am telling you that I might not be available, if I decide to take the job
Okay all the best
I figured out the Django problem
C
However
What?
All you need to do is install python3 -devel
Or python3-dev
C
Which is used for supplying Python.h
Oh
C
And does not come installed by default on CentOS
Okay
C
Because python3 doesn't come by default either
Great
Fix that and we will move on
What's gonna be ur job title?
Network engineer?
CAD engineer
C
I just told you how to fix it

image.png
image.png
i checked if python3-devel is installed
from pip dude... anaconda doesn't look at OS packages
https://pypi.org/project/devtools/
C
You are literally a python developer, how do you know so little about python
there's sqlight error

image.png
image.png
after this, i want you to build a websocket viewer and controller
And I want a triple icecream
C
Btw, told you not to use outdated CentOS
kkk isn't it cold there?
it's below 10 celsius here
okay
And I have no idea what you mean by websocket viewer and controller
C
Like, you want an MVC project?
you said you can build one.. remember? when I told you about a V-touch or an eye-tracker we are testing at our lab.
C
That was a long time ago
it is displaying the x-y values of my fingerpoints.. I want the values streamed into Unity
I forgot literally everything about it
C
Unity doesn't work on Linux, so tough luck
that's about 12 days ago
Can't develop it
Tony, this is not a small job to do... and if i were to do it, 50$ would not cut it
C
I am not building a sensor from the ground up for 50$
i don' tmean for that case.. I meant as a way to view and pass traffic to different ports.. .such control or interface I am talking about
how much are you talking about?
You need a class, in C#, because Unity uses that, to send data async so that some other application can take the data and do something with it
C
Are we talking just about the networking middleware that you want to integrate with your application?
for general purpose.. for example.. I want to use it as an interface for webhook
so that I can view and do something about traffics arsing from for example http request
get post such things
this should be built in python
What EXACTLY do you want Tony?
C
So what I said + an interactive interface so you can do something about traffic...

You want sockets or HTTP requests?
aren't they be in one app?
Different implementations... you can implement HTTP in sockets, but it is really hard... but you cant implement sockets in HTTP
So I am asking you what EXACTLY is it that you want?

Tell me what the application should do, and have.
C
So we can avoid the "But I also wanted this other thing" carousel
ws://ip:port http:ip:port
both
?
C
Application, Tony... What do you want it to do and look like, and what functionalities should it have?
when you run python server.py runserver ip port
I want to have this control in the app
So modifying an existing app or making a new one?
What control
?
Tony...
What do you want it to do and look like, and what functionalities should it have?
C
"I want a websocket app that can have control over" is no explanation at all
let's talk later.. i was thinking you would know what I was talking about
but in this case, I need to collect some more materials.
I think that is better
C
I know what you want, but there may be differences of opinion when it comes to design and functionalities
gee
I am not talking about a commercial or deployable quality... dimimtrije
C
I might make a websocket app that you can control that is literally nothing like you wanted
kk..
That is why I need YOU to tell me what you want
C
And I will make it
that's some bonus for me.. you always amaze me
C
Think on it and then you can tell me the details of how you want the app to function, if you want to have a graphical interface, if you want this or that, etc.
okay
you may consider this as an integral part of your netbox
you can still call it a netbox
NetBox is a calculator
For networking
Not a websocket
C
What are you even talking about
it will be nice to have that too
you see..
...
Have you ever heard of the saying
Jack of all traits, master of none
?
C
Statistically, if you have an application that does a million things
you see..
C
It will be bad at any one of those things
you will have see thihgs from the layerman's view
C
Instead, a better way would be to have an application that does one thing, and does it well
laymans' view
the one you are going to build can make a hit.. i am sure of it.. if it's free
I am seeing it as you are describing it... a network calculator with websockets and an interface for socket control...
NetBox literally has no functionalities tied to, or related to, what you are asking
It is like having Spire be an automation solution, but also a disk cleaner
C
Literally why
what is an Interface?
C
Or having Django be an antivirus software
i mean a literal meaning of it
C
In programming or like a UI
don't be sarcastic...listen.
I was thinking hard on this
from the time I was trying to figure out how to channel the data to the unity app
and from the moment I was trying to figure out .. to visualize the traffic going on when I triggered a webhook
and i wished if can view and have control over them
it would be a net solution to many layman
neat
not net
In programming, an interface is an abstract class that specifies implementation rules for the classes that implement it.

User Interface is an abstract term for an application that implements a specific way of presenting it's functionalities to the user
Usually involving graphics
C
Hence, GUI or Graphical User Interface
okay..
that's what I am talking about
gui is generally a collection of many stuffs
You can channel data literally in any way possible, even using Spire, Ansible, and even low-level sockets
C
Literally any protocol for transporting data will do
can we build some kind of prototype?
test if both http and ws protocols can live together in one interface?
Build something that can be used as an automation solution which you can use to send and receive data with?
C
You mean literally Spire?
kkk
how I wish for
C
Of course they can, but not at the same time...
I think you and I need to get together for a cup of coffee or something
gui means
C
I think that you sorting it all out and then telling me what you want is a much better option
okay
one step each time
before you are hired.
let's do something beautiful
can you tell me your price first?
no matter what.
you should code it in python
what happens to teaching me network programming?
Nothing happened to it, you just didn't say anything about it
I assumed you just wanted to do it via Udemy or smthn
C
I need to know what I will be making before telling you how much it will cost
I will just read your chats.. for a while.. I can't use my hands for a little while...
C
I am not even going to ask why
kk
Regarding everything, if you want webhooks + GUI + additional functionalities, it is going to cost more than 200$
Just a fair warning
I absolutely do not like web development, so if you insist on having a web interface, then tough luck, I am going to charge double
Or, I could do backend for webhooks and such, and you can have another freelancer do web stuff
Up to you
C
But this is, in my estimate, not going to be a 50$ job
thanks for the fair warning. I think I will pass this time.
You won't find it for cheaper. Everything comes at a cost. You can pay someone who doesn't value their work less, but you will get a broken product
But, as you wish...
Optimally, you could learn how to do it yourself
And then pay 0$
Or try to imagine what it would be like if you company paid you pennies
For your hard work
C
You wouldn't be happy, I am sure
Yeah. It's just affordability
With everything you wanted, you won't get it for cheaper
I actually named an extremely reasonable price
C
Programming is hard... nobody is going to do all that work for a fifty
I know
And neither am I
There is a line, and I have been pretty lenient with you, because I like you, so I am, again, giving you the lowest offer possible
C
If you don't like it, there are always other Freelancers, of course
it's okay. my comrade.
don't put a mind to it. Let's pass and move on
08 DEC 2019 · 10:50 AM
C
Whatever you say
you are still up?
good night
08 DEC 2019 · 9:03 PM
I was
C
Got back from a gig
09 DEC 2019 · 1:10 AM
hi
from a gig?
i got a question about django db.
did you copy them or did you move them?
Copy
https://github.com/DeeDee-CX330/Spire-Binaries
Made your life easier
C
For your presentation and such
a new repo?
C
Spire Binaries
windows and linux binaries
C
So you don't have to fiddle with dotnet
about my django.. where did the db books folder come from?
I am confused with which is which
I told you in chat
Scroll up
I hate repeating myself
C
And I forgot

image.png
image.png
plz tell me where is the db

oscarBooks.png
oscarBooks.png
I forgot
Hey, Tony, what did you have for breakfast on April 23rd, 2015?
C
Did you, perhaps, forget?
Unlike the breakfast I had back then, you have the lead and the path you can revisit
why are you saracstic?
sarcastic
09 DEC 2019 · 3:01 PM
how does the windows spire work?
Same as Linux one
I need to add a masterlist to the slave, so it doesn't accept requests from just anyone
I will do that later
In the meantime, the binaries are up to date
C
As you might have guessed, pushing and pulling binaries takes a lot of bandwidth
Plz explain more in details. I honestly forgot
Maybe you should read the tutorial on GitHub
Instead of me literally telling you something that was already explained there
C
It is not my fault that you are forgetful
if this is the first time.. maybe I will pore through your documentation. Now I am so confused with your versions
so bear with me.
you see.. you told me you found my db... but when I am trying to migrate the db, it's not there.. it's empty.
even though csv and images are there.
with your attitude, we got probably nothing to talk about.. if I can do it by myself, why do I turn to you? That was your job to migrate my original server to a new one.
this is all the beginning of the server.. because when I migrated.... all of my psswords I saved in the browser is lost
C
There are tons of .db-s on your system. I found your images and your .csv files, but without knowing what your db name is, i can't magically find it.

And since you did not tell me what the name is, then I cannot find it.

That is as simple as it gets.
so i will have to figure out the passwd too
you said you found.
C
I found a database which i believed was the right one... I told you I didn't find it, but found csv-s and images.

You aren't listening, Tony
you can explain to me.. even that .. instead of throwing some thorny stuffs at me
maybe so..
because eventually.. what I am telling you is what you already told me
but somehow nothing changes.. I don't have my django
so it's a lot less I got from the server i used to have... i regret that I have decided to migrate it
C
I didn't know what I was looking for because you didn't know what I should look for either.

And sure, I found images and .csv files, but if you want me to go through hundreds of sqlite databases manually to figure out which one it is, then that is going to cost. A lot.

Also, it was YOUR job to put everything you wanted into the Move folder, and I told you to do that like a million times. If you didn't put it there, then it wasn't important. Simple.As.That
it will happen again again, dimitrije. You can't blame your customer for that.
why did you say then you would fix my django apps?
C
I told you to put everything into the folder. You said Ok. If it was not there, then it wasn't important
you know what.. it's not that you left out something
I have a cloned repo on my local pc
whatever is there is there in the server.
I just unziped the AutoInstall file onto a new server, and checked the contents
it's there..
C
Because I changed my mind. I have little time to work for free right now. I have paying employers and my own personal projects I need to attend to.

I did all of the jobs you gave me. Django, finding the db, and other stuff was just an afterthought, which I cannot attend to at this point.
but the django is broken.
it won't load up the images and stuffs
my cart is empty
If you freshly cloned the repo and it is broken, then the problem is in the code.
Not my job to fix it. Especially not for ree
C
Free
even though I got the images and csv files.. which were created by the django app itself.. I dind't put them in a csv file
got you
you were supposed to fix them.. should I go back to our chats and bring it to your attention?
I don't want to waste my time
good luck with your job and happy life ever after. Dimitrije. My comrade
I was supposed to migrate the server. I was, also, supposed to create your resume backend. I was, also, supposed to create something you can integrate with webhooks.
C
All of which I did
what I am saying is your recent wording
not one month ago
got it..
let's save it
C
I said I will fix Django, but I don't have time right now.

Unless you can give me the db name, then I cannot find it. I told you to look at what I found.
you go on living your life.. I will cheer for you. but I won't give you a second job
C
Same way I tell you to look at code, and you don't
no more
Sure
C
Your choice.
I will not discuss my work with you anymore. that's when I think I am not comfortable with.
C
No problem. Do as you see fit
okay
thanks for everything ... good luck
You too
Spire is still free to use, if you want to
C
But do read the README. I modified it.
maybe or maybe not. I am not sure.. but in my current sitatuion, I don't want to involve you any more
I am not asking you to.
C
You don't involve Linus Torvalds when you use Linux.
as i said , i don't want to pore over you dcumentation
any more
it lieterally hurts
Okay. As I said, do as you see fit.
C
But my docs are top-tier
look, I am not trying to criticize you, but I've been dealing with programmers here on the frelancer for the last couple of months
you should be more open-minded
you can come back to your pieces after 10 years, then your standard would be differenet
C
Do not really care about other freelancers. It is not my job to care about how other people do their job. I do my job as best as I can, and, might I say, I do it very well.
I don't think i can say more without you considering as a personal confrontation. I will hod my tongue, please be open-minded
the world is big. the ones here are just same kinds. The biggies are not around here.
Whatever you say, man.
C
I mean, you are the one hiring. So if you think you are hiring kids, then that is on you.
21 NOV 2020 · 12:22 PM
Hi
I thought you left Freelanc
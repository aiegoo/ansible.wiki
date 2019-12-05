1. In the webhook your URL will be http://52.79.239.222:8000/payload/webhook_a - that last part is an argument for repository name. In case you want to use the same python+bash combo script for multiple repos, you can use it without changing, just update the webhook

2. Now in the python script, I call the bash script with a positional argument with the name of the repository

3. The bash script cd's into the directory and does a git pull.

Now here, one thing I observed is that we were running the python script from the same repository which we wanted to update. That was causing some issues. So I'm running the python script outside the repository on the server. Just anywhere other than the repository which is going to get updated because with the git pull, the nohup also gets changed and it causes some unexpected results.
So I created a new folder outside the repo folder, and there I made the two scripts - git_hook.py and git_pull.sh
![image](https://user-images.githubusercontent.com/42961200/70239880-7ea9e300-17af-11ea-9f7f-46042e82e2bf.png)
![image](https://user-images.githubusercontent.com/42961200/70239957-a731dd00-17af-11ea-8312-3b9f385fa077.png)
![image](https://user-images.githubusercontent.com/42961200/70239988-b9ac1680-17af-11ea-809b-07c7d5fe6220.png)

For email I think we should use an external email service
such as Gmail SMTP or in case this is production-use we should use something like SendGrid

![image](https://user-images.githubusercontent.com/42961200/70240368-730aec00-17b0-11ea-8ad6-3e1785abc663.png)

> URL: http://206.189.40.80/
user: root
pwd: 8v7xoPSm0(qQk
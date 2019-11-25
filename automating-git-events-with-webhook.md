# Webhook actions scripts from bare repo to hooks setup
> bash_profile to get the secret_key
```
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

# User specific environment and startup programs

PATH=$PATH:$HOME/bin

export PATH

WEBHOOK_SECRET_KEY='Github_secret123#'
export WEBHOOK_SECRET_KEY
```

---
---
> below is the closest I can recreate to the situation I have at work.
<article>
<header>
<h1>Using Git to manage a web site</h1>
</header>

<p>
The HTML source for my (i.e., this) web site lives in a
<a href="http://git.or.cz">Git</a> repository on my local workstation.
This page describes how I set things up so that I can make changes live
by running just "<code>git push web</code>".

</p><p>
The one-line summary:
<a href="http://www.kernel.org/pub/software/scm/git/docs/git-push.html">push</a>
into a
<a href="http://www.kernel.org/pub/software/scm/git/docs/git-remote.html">remote</a>
repository that has a detached work tree, and a
<a href="http://www.kernel.org/pub/software/scm/git/docs/githooks.html"><code>post-receive</code> hook</a>
that runs "<code>git checkout -f</code>".

</p><h2>The local repository</h2>

<p>
It doesn't really matter how the local repository is set up, but for the
sake of argument, let's suppose you're starting one from scratch.

</p><pre class="excerpt">$ mkdir website &amp;&amp; cd website
$ git init
Initialized empty Git repository in /home/ams/website/.git/
$ echo 'Hello, world!' &gt; index.html
$ git add index.html
$ git commit -q -m "The humble beginnings of my web site."
</pre>

<p>
Anyway, however you got there, you have a repository whose contents you
want to turn into a web site.

</p><h2>The remote repository</h2>

<p>
I assume that the web site will live on a server to which you have ssh
access, and that things are set up so that you can ssh to it without
having to type a password (i.e., that your public key is in
<code>~/.ssh/authorized_keys</code> and you are running
<code>ssh-agent</code> locally).

</p><p>
On the server, we create a new repository to mirror the local one.

</p><pre class="excerpt">$ mkdir website.git &amp;&amp; cd website.git
$ git init --bare
Initialized empty Git repository in /home/ams/website.git/
</pre>

<p>
Then we define (and enable) a post-receive hook that checks out the
latest tree into the web server's DocumentRoot (this directory must
exist; Git will not create it for you):

</p><pre class="excerpt">$ mkdir /var/www/www.example.org
$ cat &gt; hooks/post-receive
#!/bin/sh
GIT_WORK_TREE=/var/www/www.example.org git checkout -f
$ chmod +x hooks/post-receive
</pre>

<p>
Note: earlier versions of this howto depended on setting the git config
variables core.worktree to the target directory, core.bare to false, and
receive.denycurrentbranch to ignore. But these changes are not needed if
you use GIT_WORK_TREE (which didn't work when I first wrote the howto),
and the remote repository can remain bare.

</p><p>
Back on the workstation, we define a name for the remote mirror, and
then mirror to it, creating a new "<code>master</code>" branch there.

</p><pre class="excerpt">$ git remote add web ssh://server.example.org/home/ams/website.git
$ git push web +master:refs/heads/master
</pre>

<p>
On the server, <code>/var/www/www.example.org</code> should now contain
a copy of your files, independent of any <code>.git</code> metadata.

</p><h2>The update process</h2>

<p>
Nothing could be simpler. In the local repository, just run

</p><pre class="excerpt">$ git push web
</pre>

<p>
This will transfer any new commits to the remote repository, where the
<code>post-receive</code> hook will immediately update the
<code>DocumentRoot</code> for you.

</p><p>
(This is more convenient than defining your workstation as a remote on
the server, and running "<code>git pull</code>" by hand or from a cron
job, and it doesn't require your workstation to be accessible by ssh.)

</p><h2>Notes</h2>

<p>
A few more things bear mentioning.

</p><p>
First, the work tree (<code>/var/www/www.example.org</code> above) must
be writable by the user who runs the hook (or the user needs sudo access
to run git checkout -f, or something similar).

</p><p>
Also, the work tree does not need to correspond exactly to your
<code>DocumentRoot</code>. Your repository may represent only a
subdirectory of it, or even contain it as a subdirectory.

</p><p>
In the work tree, you will need to set the environment variable
<code>GIT_DIR</code> to the path to <code>website.git</code> before you
can run any git commands (e.g. "<code>git status</code>").

</p><p>
Setting <code>receive.denycurrentbranch</code> to "<code>ignore</code>"
on the server eliminates a warning issued by recent versions of git when
you push an update to a checked-out branch on the server. (Thanks to
Miklos Vajna for pointing this out.)

</p><p>
You can push to more than one remote repository by adding more URLs
under the <code>[remote "web"]</code> section in your
<code>.git/config</code>.

</p><pre class="excerpt">[remote "web"]
    url = ssh://server.example.org/home/ams/website.git
    url = ssh://other.example.org/home/foo/website.git
</pre>

<p>
There are also other hooks. See
<a href="http://www.kernel.org/pub/software/scm/git/docs/githooks.html">githooks(5)</a>
for details. For example, you could use <code>pre-receive</code> to
accept or deny a push based on the results of an
<a href="http://validator.w3.org">HTML validator</a>. Or you could do
more work in the <code>post-receive</code> hook (such as send email to
co-maintainers; see <code>contrib/hooks/post-receive-email</code>).

</p><p>
I wrote this after reading Daniel Miessler's piece on
<a href="http://dmiessler.com/blog/using-git-to-maintain-your-website">Using
Git to maintain your website</a>. He pushes to a bare repository on the
server and pulls changes into a second clone that is used as the
DocumentRoot. My implementation has fewer moving parts, and keeps .git
separate from the DocumentRoot.

</p><p>
Note: some people have reported that this strategy doesn't work under
git 1.5.4.3 (because the <code>git checkout -f</code> fails). I know
it does work with 1.6.x. I haven't investigated further.

</p><h2>Variants</h2>

<p>
These are links to articles that readers have sent me. I have glanced at
them before linking, but I haven't tried out the instructions myself.

</p><ul>
 <li><a href="http://blog.thiagobelem.net/automatizando-a-instalacao-deploy-e-atualizacao-de-sites-com-git/">Brazilian Portuguese</a>
 by Thiago Belem.
 </li><li><a href="http://blog.woodylabs.com/2012/01/1and1-web-hosting-git-installing-it-for-singular-dev/">A 1and1-specific guide</a>
 by Woody Hayday.
 </li><li><a href="https://digitalcomet.be/blog/ssh-and-git-on-one-dot-com/">A one.com-specific guide</a>
 by Pieter Jan De Smedt.
</li></ul>
</article>

---
---
> first article collected on nov 16 approximately
<article itemscope="" itemtype="http://schema.org/Article" itemprop="mainEntityOfPage">
      <meta itemprop="url" content="https://dev.to/_mertsimsek/automating-git-events-with-github-webhook-39dg">
      <meta itemprop="image" content="https://res.cloudinary.com/practicaldev/image/url2png/s--MsJibsDS--/c_fill,g_north,h_400,w_800/https://dev.to/social_previews/article/92932%3Fbust%3D0-Automating%20Git%20Events%20with%20Github%20Webhook-true">
      <div itemprop="publisher" itemscope="" itemtype="https://schema.org/Organization">
        <div itemprop="logo" itemscope="" itemtype="https://schema.org/ImageObject">
          <meta itemprop="url" content="https://practicaldev-herokuapp-com.freetls.fastly.net/assets/android-icon-192x192-0409854849dca4043b26f85039b8c3d42cbac2bd8793fec1004eb389fa153877.png">
          <meta itemprop="width" content="192">
          <meta itemprop="height" content="192">
        </div>
        <meta itemprop="name" content="DEV Community">
      </div>
      <section>
          <div class="blank-space"></div>
      </section>
      <header class="title" id="main-title">
        <h1 class="medium" itemprop="name headline">
          Automating Git Events with Github Webhook
        </h1>
        <h3>
          <span itemprop="author" itemscope="" itemtype="http://schema.org/Person">
            <meta itemprop="url" content="https://dev.to/_mertsimsek">
            <a href="/_mertsimsek" class="author">
              <img class="profile-pic" src="https://res.cloudinary.com/practicaldev/image/fetch/s--YN69ibBx--/c_fill,f_auto,fl_progressive,h_50,q_auto,w_50/https://thepracticaldev.s3.amazonaws.com/uploads/user/profile_image/90932/aa235d36-3817-4194-9a22-ac865c098052.jpg" alt="_mertsimsek profile image">
              <span itemprop="name">Mert Simsek</span>
            </a>
          </span>
            <a href="http://twitter.com/_mertsimsek"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 612 612" role="img" aria-labelledby="apmvrm2e3tjr6r9db7xwgsku0f0pp3ke" class="icon-img" height="18" width="18"><title id="apmvrm2e3tjr6r9db7xwgsku0f0pp3ke">twitter logo</title><path d="M612 116.258c-22.525 9.98-46.694 16.75-72.088 19.772 25.93-15.527 45.777-40.155 55.184-69.41-24.322 14.378-51.17 24.82-79.775 30.48-22.906-24.438-55.49-39.66-91.63-39.66-69.333 0-125.55 56.218-125.55 125.514 0 9.828 1.11 19.427 3.25 28.606-104.325-5.24-196.834-55.223-258.75-131.174-10.822 18.51-16.98 40.078-16.98 63.1 0 43.56 22.182 81.994 55.836 104.48-20.575-.688-39.926-6.348-56.867-15.756v1.568c0 60.806 43.29 111.554 100.692 123.104-10.517 2.83-21.607 4.398-33.08 4.398-8.107 0-15.947-.803-23.634-2.333 15.985 49.907 62.336 86.2 117.253 87.194-42.946 33.655-97.098 53.656-155.915 53.656-10.134 0-20.116-.612-29.944-1.72 55.568 35.68 121.537 56.484 192.44 56.484 230.947 0 357.187-191.29 357.187-357.188l-.42-16.253C573.87 163.525 595.21 141.42 612 116.257z"></path></svg>
</a>
            <time itemprop="datePublished" datetime="2019-03-21T16:42:58Z" title="2019년 3월 22일 금요일 오전 1:42:58">Mar 21</time>
          <span class="published-at">・2 min read</span>
          <span class="action-space" id="action-space"></span>
        </h3>
          <div class="tags">
              <a class="tag" href="/t/git" style="background-color:#F54D27;color:#413932">#git</a>
              <a class="tag" href="/t/php" style="background-color:#23A1AA;color:#FFFFFF">#php</a>
              <a class="tag" href="/t/webdev" style="background-color:#562765;color:#ffffff">#webdev</a>
              <a class="tag" href="/t/beginners" style="background-color:#008335;color:#FFFFFF">#beginners</a>
          </div>
      </header>
      <div class="body" data-article-id="92932" id="article-body" itemprop="articleBody">
        

<p>Webhooks allow you to build or set up integrations which subscribe to certain actions on GitHub.com. When one of those events is triggered, Github sends a HTTP POST payload to the webhook's configured URL. Webhooks can be used to update an external issue tracker, trigger CI builds, update a backup mirror, or even deploy to your production server. You're only limited by your imagination. If you would like to configure URL or events, you are supposed to run this url the following.</p>

<p><a href="https://github.com/%5Bowner%5D/%5Brepository%5D/settings/hooks">https://github.com/[owner]/[repository]/settings/hooks</a>. </p>

<p>You'll see this page on that and click the <strong>Add webhook</strong> button to configure our new webhook.</p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--FG6s3z8s--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/9g49g2mg4pbjrasyo7fz.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--FG6s3z8s--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/9g49g2mg4pbjrasyo7fz.png" alt="alt text"></a></p>

<p>After the typing your password, from now on you are able to configure first webhook. It's truly so straightforward.</p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--uBEnAyMb--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/kwfykcgytaqvzxaz8gks.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--uBEnAyMb--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/kwfykcgytaqvzxaz8gks.png" alt="alt text"></a></p>

<p>At this point, we're supposed to type a payload url. It should be the file which welcomes the payload from Github. And secret sections helps to authorization. After a webhook creation, Github sends a request with this secret. If the secret is same with our response from that file, Github figures out that. To allow that, I've created a PHP file <code>github_webhook.php</code> like this.</p>



<div class="highlight"><pre class="highlight php"><code><span class="cp">&lt;?php</span>

<span class="k">echo</span> <span class="s1">'thisismertblogsecret'</span><span class="p">;</span>
</code></pre></div>



<p>If everything is smooth, you will have been seen Webhook list on your Github setting page. From now on, all push events will have been sent your payload url. To handle the request, I've changed the file.</p>



<div class="highlight"><pre class="highlight php"><code><span class="c1">#echo 'thisismertblogsecret';</span>

<span class="k">if</span> <span class="p">(</span><span class="nv">$_POST</span> <span class="o">&amp;&amp;</span> <span class="nv">$_POST</span><span class="p">[</span><span class="s1">'payload'</span><span class="p">]){</span>
    <span class="nv">$payload</span> <span class="o">=</span> <span class="nb">json_decode</span><span class="p">(</span><span class="nv">$_POST</span><span class="p">[</span><span class="s1">'payload'</span><span class="p">],</span> <span class="kc">true</span><span class="p">);</span>
    <span class="k">if</span> <span class="p">(</span><span class="nb">isset</span><span class="p">(</span><span class="nv">$payload</span><span class="p">[</span><span class="s1">'ref'</span><span class="p">])</span> <span class="o">&amp;&amp;</span> <span class="nv">$payload</span><span class="p">[</span><span class="s1">'ref'</span><span class="p">]</span> <span class="o">==</span> <span class="s1">'refs/heads/master'</span><span class="p">){</span>
        <span class="nb">exec</span><span class="p">(</span><span class="s2">"/usr/bin/git pull origin master &gt;&gt; ./webhook.log 2&gt;&amp;1 &amp;&amp; echo $(date) &gt;&gt; ./webhook.log"</span><span class="p">);</span>
    <span class="p">}</span>
<span class="p">}</span>
</code></pre></div>



<p>Well, we've simple a file. It handles the requests from Github events. If the request to push, it runs the pull command. And it sends the output a file <code>webhook.log</code> named. Let's make a test.I am going to send push command and it will be running pull command.</p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--WIuUXC2l--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/qf8ga3txf6yxwhg4x5cu.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--WIuUXC2l--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/qf8ga3txf6yxwhg4x5cu.png" alt="alt text"></a></p>

<p>As you see, the output was typed into our log file. In addition, pull process was succeed.</p>

<h2>
  <a name="common-errors" href="#common-errors" class="anchor">
  </a>
  Common Errors
</h2>

<p><strong>1-) error: cannot open .git/FETCH_HEAD: Permission denied</strong></p>

<p>Just run this commands the following.</p>



<div class="highlight"><pre class="highlight shell"><code><span class="nb">chown </span>root:nginx .git/FETCH_HEAD

<span class="nb">chmod </span>775 .git/FETCH_HEAD
</code></pre></div>



<p><strong>2-) Permission denied (publickey). fatal: Could not read from remote repository.</strong></p>

<p>This is easy as well. Imagine that, <strong>github_webhook.php</strong> is run by Nginx user. Not root user. So, every user has a key in Ssh connections. You are supposed to create a key for Nginx user.</p>



<div class="highlight"><pre class="highlight shell"><code><span class="nb">sudo</span> <span class="nt">-u</span> nginx ssh-keygen <span class="nt">-t</span> rsa
</code></pre></div>



<p>You could see the keys with this path, <code>/var/lib/nginx/.ssh/</code>.</p>

<p>Right, then you have to add this key into deploy keys of the repository, <a href="https://github.com/%5Bowner%5D/%5Brepository%5D/settings/keys">https://github.com/[owner]/[repository]/settings/keys</a>. From now on, you will able to get rid of that.</p>

<p>Well, my talking is over about that. In some cases, Github Webhook is truly helpful for developers. If you have any questions or trouble don't hesitate to type.</p>

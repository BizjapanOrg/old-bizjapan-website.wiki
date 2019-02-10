Welcome to the Bizjapan-Website code!

Please follow the instructions below.

# How to use Git on your PC
<ol>
	<li>Open Command line. I recommend useing iterm
***
</li>
</ol>

<ol>
	<li>Create a new directory on the command line</li>
</ol>
<ol>
	<li>Create a new repository on the command line</li>
</ol>

<p>Change to a folder you want to make your local repository (file system)</p>

<pre><code>cd ~/local-repository-folder/</code></pre>

<p>This will be your master folder, </p>

<ol start="2">
	<li>Initialize git</li>
</ol>

<p>now if your are using git for the first time, you need to initialize git</p>

<pre><code>git init</code></pre>

<ol start="3">
	<li>Add files to repository</li>
</ol>

<p>Put everything on your local-repository-folder to local repository</p>

<pre><code>git add -A</code></pre>

<ol start="4">
	<li>Link the repository to your remote repository in GitHub account</li>
</ol>

<pre><code>git remote add origin git@github.com:github-username/github-repositoryname.git</code></pre>

<ol start="5">
	<li> push your master to the origin (i.e remote repository)</li>
</ol>

<pre><code>git push -u origin master</code></pre>

<p>Now see your git status, you should be in master directory</p>

<pre><code>git status</code></pre>

<blockquote>
<p>On branch master</p>

<p>nothing to commit (working directory clean)</p>
</blockquote>

<ol start="6">
	<li>Make your branch directory and move into it</li>
</ol>

<pre><code>git checkout -b &lt;your-branch&gt;</code></pre>

<p>check out all the branches</p>

<pre><code>git branch</code></pre>

<blockquote>
<p>master</p>

<p>your-branch-name</p>
</blockquote>

<ol start="7">
	<li>Make some changes in the branch directory</li>
</ol>

<p>Make some changes in the branch directory by creating a readme.md file</p>

<pre><code>echo &#39;# learning-rails&#39; &gt;&gt; readme.md</code></pre>

<ol start="8">
	<li>Add readme.md file to your local repository and commit it</li>
</ol>

<p>add this new file using</p>

<pre><code>git add your-file-name</code></pre>

<p>or, add all the files/folders in the directory using</p>

<pre><code>git add .</code></pre>

<p>Or</p>

<pre><code>git add -A</code></pre>

<p>Then commit these modification to the existing files</p>

<pre><code>git commit -m &#39;title of your change&#39;</code></pre>

<p>Or, you could use this one command to add and commit at once</p>

<pre><code>git commit -a -m &#39;title of your change&#39;</code></pre>

<ol start="9">
	<li>Merge this branch to the master of your local repository</li>
</ol>

<p>Move to master directory</p>

<pre><code>git checkout master</code></pre>

<p>Merge the branch directory into master</p>

<pre><code>git merge &lt;your-branch&gt;</code></pre>

<p>Now, we can delete this one</p>

<pre><code>git branch -d &lt;your-branch&gt;</code></pre>

<blockquote>
<p>deleted branch your-branch</p>
</blockquote>

<ol start="10">
	<li>Now push the changes to your remote repository</li>
</ol>

<p>Since we already pushed once , we can omit origin master</p>

<pre><code>git push</code></pre>
11. Check your current remote repository
<pre><code>git remote -v</code></pre>
>origin	git@github.com:<github-username>/<github-repository>.git (fetch)
>origin	git@github.com:<github-username>/<github-repository>.git (push)

12. Remove your current remote repository
<pre><code>git remote remove origin</code></pre>

13. Add new remote repository
<pre><code>git remote -u add origin git@github.com:<github-username>/<github-repository>.git</code></pre>


# FTP Server Setup


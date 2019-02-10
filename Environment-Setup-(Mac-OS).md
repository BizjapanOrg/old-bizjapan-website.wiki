Welcome to the Bizjapan-Website code!

Please follow the instructions below.

# How to install git in your PC

### Connect your git to github

https://prog-8.com/blogs/git-preparation-mac

### Deploy your first commit to Bizjapan-Website.

1. Open commandline（If you have, Iterm）.

2. Go to your directory, enter this command to enter directory you want to add `Bizjapan-Website` to.

`$cd [Repositry-name]`

3. 
git config --global user.name "First-name Family-name"
git config --global user.email "username@example.com"
git config --global color.diff auto
git config --global color.status auto
git config --global color.branch auto
#git config --global push.default simple
git config --global core.precomposeunicode true
git config --global core.quotepath false

> https://qiita.com/wnoguchi/items/f7358a227dfe2640cce3

[Adding a new SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

3. Initial commit

Set HEAD to your directory

`git init` 

First empty commit

`git commit --allow-empty -m "first commit"` 

First push

`git push origin master`

4. Check github. If your commit was shown on the top page, you're ready to use!

# FTP Server Setup


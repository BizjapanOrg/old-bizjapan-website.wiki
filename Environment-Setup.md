Welcome to the Bizjapan-Website developers community!
Please follow the instructions below.

# How to install git on your PC

### Deploy your first commit to Bizjapan-Website.

1. Open command line

Recommendations
Mac users: Iterm
Windows users: ???

> Reference

> [Windowsで使えるターミナルとシェルのまとめ](https://qiita.com/Ted-HM/items/9a60f6fcf74bbd79a904)

2. Go to your directory, enter this command to enter directory you want to add *Bizjapan-Website* to.

`cd [Repositry-name]`

3. Github setups

`git config --global user.name "Your-First-name Your-Family-name"`

`git config --global user.email "yourname@example.com"`

`git config --global color.diff auto`

`git config --global color.status auto`

`git config --global color.branch auto`

`git config --global core.precomposeunicode true`

`git config --global core.quotepath false`

> Reference
> [Gitをインストールしたら真っ先にやっておくべき初期設定](https://qiita.com/wnoguchi/items/f7358a227dfe2640cce3)

4. Create SSH Key

`mkdir ~/.ssh`

`cd .ssh`

`ssh-keygen -t rsa -C {Githubメールアドレス} -f {作成する鍵の名前}`
Just press enter when asked for  

5. [Adding a new SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

Check if it is active.
`ssh -T git@github.com`

If the message below appeared, success!
`Hi {yourname}! You've successfully authenticated, but GitHub does not provide shell access.` 

> Reference

> [[備忘] 複数Githubアカウントでssh接続設定(config)を使い分ける手順
](https://qiita.com/wnoguchi/items/f7358a227dfe2640cce3)

6. Clone remote repository to local repository.

`git clone git@github.com:hirkame/Bizjapan-Website.git`

`cd Bizjapan-Website`

`git remote add origin git@github.com:hirkame/Bizjapan-Website.git`

Check if git url is set properly.
`git config remote.origin.url`

7. Initial commit

Set HEAD to your directory

`git init` 

First empty commit

`git commit --allow-empty -m "first commit"` 

First push

`git push origin master`

> Reference

> [Gitの最初のコミットは空コミットにしよう](https://qiita.com/NorsteinBekkler/items/b2418cd5e14a52189d19)

8. Check github. If your commit was shown on the top page, you're ready to use!

### Reference for bigginers!

[【Mac】Gitの環境構築](https://prog-8.com/blogs/git-preparation-mac)

# FTP Server Setup

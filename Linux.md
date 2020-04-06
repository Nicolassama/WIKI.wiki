# Linux_コマンド
​
## 基本コマンド
​
### Rootユーザーに変更
​
    $ su - [ENTER]
    password:
​
### OS, アプリケーションのアップデート
​
    $ dnf update -y
​
### OSシャットダウン
​
    $ shutdown -h now
​
### OS再起動
​
    $ shutdown -r now
    or
    $ reboot
​
## VirtualBox 画面最大化の対応
​
```
$ dnf -y install epel-release
$ dnf -y update
$ dnf install gcc kernel-devel kernel-headers dkms make bzip2
$ reboot
​
メニュー - デバイス - Guest Additions CD イメージの挿入 → 実行
```
​
## アプリケーションのインストール
​
### Chrome
​
```
$ vi /etc/yum.repo.d/google-chrome.repo
```
​
```
[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/$basearch
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub
```
​
```
$ yum install google-chrome-stable
```
​
### Slack
​
```
rpmにてインストール
```
​
### terminator
​
```
$ sudo dnf copr enable mattrose/python3-terminator
$ sudo dnf repolist
$ sudo dnf install terminator
```
​
## 各種パッケージのインストール
​
```
$ sudo dnf install wget curl htop git
```
折りたたむ




matuzawa  15:45
cd ~ （編集済み） 
15:49
git clone git://github.com/creationix/nvm.git .nvm
15:49
source ~/.nvm/nvm.sh
15:49
nvm ls-remote
15:50
nvm install v12.16.1
15:51
node -v
15:51
npm update -g
15:53
sudo dnf install vim
15:54
Linux_コマンド.md 
# Linux_コマンド
​
## 基本コマンド
​
### Rootユーザーに変更
​
    $ su - [ENTER]
    password:
​
### OS, アプリケーションのアップデート
​
    $ dnf update -y
​
### OSシャットダウン
​
    $ shutdown -h now
​
### OS再起動
​
    $ shutdown -r now
    or
    $ reboot
​
## VirtualBox 画面最大化の対応
​
```
$ dnf -y install epel-release
$ dnf -y update
$ dnf install gcc kernel-devel kernel-headers dkms make bzip2
$ reboot
​
メニュー - デバイス - Guest Additions CD イメージの挿入 → 実行
```
​
## アプリケーションのインストール
​
### Chrome
​
```
$ vi /etc/yum.repo.d/google-chrome.repo
```
​
```
[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/$basearch
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub
```
​
```
$ yum install google-chrome-stable
```
​
### Slack
​
```
rpmにてインストール
```
​
### terminator
​
```
$ sudo dnf copr enable mattrose/python3-terminator
$ sudo dnf repolist
$ sudo dnf install terminator
```
​
## 各種パッケージのインストール
​
```
$ sudo dnf install wget curl htop git vim
```
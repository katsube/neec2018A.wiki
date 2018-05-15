## 目次
1. [WindowsにGitをインストール](#windowsにgitをインストール)
1. [GitHubからサーバにCloneする](#githubからサーバにcloneする)
1. [ブランチ](#ブランチ)
    1. [ブランチ関連のコマンド](#ブランチ関連のコマンド)
    1. [ワークフロー](#ワークフロー)
        * [gitflow](#gitflow)
        * [GitHubFlow](#githubflow)

## WindowsにGitをインストール
※あとで書く


## GitHubからサーバにCloneする

### RSA鍵を作成
サーバ上で秘密鍵と公開鍵を作成します。

```bash
$ ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/G099A9999/.ssh/id_rsa):  ←未入力でエンター
Created directory '/home/G099A9999/.ssh'.
Enter passphrase (empty for no passphrase): ←未入力でエンター
Enter same passphrase again: ←未入力でエンター
Your identification has been saved in /home/G099A9999/.ssh/id_rsa.
Your public key has been saved in /home/G099A9999/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:T34CVa4WwzC6FwnoHLDRbit7d8xuxk2IhBofVSbOass G099A9999@ip-172-26-10-211
The key's randomart image is:
+---[RSA 2048]----+
|  oo .o.=   .    |
|   o+o.= = o     |
|  .+ ++ o = .    |
|  . B... o +     |
|   =o+..S.+      |
|  ooo....*.      |
|   oE  + o+ .    |
|  . . . B .o     |
|   . . =.        |
+----[SHA256]-----+
```

ホームディレクトリに`.ssh/`ディレクトリが作成され、その中に公開鍵と秘密鍵が作成されているので、公開鍵である`id_rsa.pub`の中身を表示し、クリップボードにコピーします。

```bash
$ ls .ssh
id_rsa  id_rsa.pub

$ cat .ssh/id_rsa.pub 
ssh-rsa AAAAB3Nza(中略)dNOWLUz/ G099A9999@ip-172-26-10-211
```

### GitHubに公開鍵を登録

先ほどの公開鍵をGitHubに登録します。
マイページから「Settings」を選択。  
![GitHub SSH Key1](image/git/config_1.png)

「SSH and GPG Keys」をクリック。  
![GitHub SSH Key2](image/git/config_2.png)

緑色の「New SSH key」をクリック。  
![GitHub SSH Key3](image/git/config_3.png)

適当なタイトルを入力し、`Key`に先ほどの公開鍵をペースト、「Add SSH key」ボタンをクリックすれば作業は完了です。    
![GitHub SSH Key4](image/git/config_4.png)


### サーバからGitHubのリポジトリをcloneしてみる
GitHub上で適当なリポジトリを作成し、Clone用のURIを取得します。この時必ず「Clone with SSH」となっていることを確認。  
![GitHub Clone1](image/git/config_5.png)


サーバに戻り`git clone`をします。以下のclone以降の文字列は先ほどコピーした物をそのまま貼り付けてください。

```bash
$ git clone git@github.com:katsube/neec2018A.git
```

このあと`git add`や`git commit`、`git push`をして実際にGitHubと連携が行われているか確認してみてください。

## ブランチ

### ブランチ関連のコマンド

#### ブランチを作成する
```bash
$ git branch (ブランチ名)
```
* `git push`した段階でremote(GitHub)にブランチが作成されます。

#### ブランチの一覧を表示
`-a`オプションを付けて実行します。
```bash
$ git branch -a
  * master
    remotes/origin/HEAD -> origin/master
    remotes/origin/master
```
* 先頭に `*` がついている行が現在自分がいるブランチ
* `master`は最初から存在しているブランチ。
* `remotes`はこの授業で言うならGitHub上のリポジトリにあるブランチを指しています。

#### ブランチを移動する
```bash
$ git checkout (ブランチ名)
```
* ブランチを移動したら`git branch -a`できちんと移動できたか確認しましょう
* 編集中のファイルが存在する場合は移動することができません
    * 編集を取り消やめ元に戻すか、`git commit`します

#### ブランチをマージする
マージしたいブランチに移動したあと、`merge`コマンドを実行します。
```bash
$ git merge (ブランチ名)
```
正常にマージされたら`git push`で`remote(GitHub)`へ反映しましょう。


### ワークフロー

#### gitflow
* [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)

#### GitHubFlow
* [日本語訳](https://gist.github.com/Gab-km/3705015)
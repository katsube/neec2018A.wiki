## 目次
1. [GitHubからサーバにCloneする](#githubからサーバにcloneする)


## GitHubからサーバにCloneする

1. サーバ上で秘密鍵と公開鍵を作成します。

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



GitHub上で適当なリポジトリを作成します。



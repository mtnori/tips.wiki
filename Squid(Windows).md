# Squidに関するメモ(まだ途中)

## ダウンロードとインストール
* 以下サイトからWindows向けインストーラをダウンロードする。  
[http://squid.diladele.com/](http://squid.diladele.com/)  
* インストーラを起動して、インストールする。  
* インストールが終わるとサービスとして自動起動する。

## BASIC認証
* パスワードファイルを作成する。  
htpasswdコマンドはApacheをインストールすれば付いてくる。

* 以下のファイルを編集する。  
[Squidのインストール先]\Squid\etc\squid\squid.conf  

* 以下の行を追加する。  
`# BASIC認証`  
`auth_param basic program D:\Squid\lib\squid\basic_ncsa_auth.exe [htpasswdのパス(相対パスでも可？)]`  
`auth_param basic children 5`  
`auth_param basic realm Squid proxy-caching web server`  
`auth_param basic credentialsttl 2 hours`  
`auth_param basic casesensitive off`  

* 以下の行をコメントアウトする。    
`#http_access allow localnet`  
`#http_access allow localhost`  

* 以下の行を追加する。  
`acl password proxy_auth REQUIRED`  
`http_access allow password`  

## SSL Bumpの設定

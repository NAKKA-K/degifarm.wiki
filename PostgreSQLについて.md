## posgreのインストール手順
postgresqlは学校でも勉強中のDBなので説明自体は省きます。  
まず、vagrantを起動させ、ssh接続させてる状態でアップデートとインストールをします。  
```
 $ sudo apt-get update
 $ sudo apt-get -y install postgresql
```

今後他ホストからのアクセスを受け付ける可能性も十分にあるため、  
```
 $ sudo vi /etc/postgresql/9.4/main/postgresql.conf
```
の58か59行目あたりに  
```
 listen_address='*'
```
を追加しておきます。  
#listen_address = 'localhost'のコメントを外して書き換えでも大丈夫です。
  

書き換えたあとはposgreを起動させます。
```
 $ sudo /etc/init.d/postgresql start
```
systemctlコマンドでも起動させることはできるみたいですが、上記に記述した方のが経験上では確実に動きました。  

## 管理者ロールの設定
まず、posgreの管理者ロールのパスワードを設定します。  
ロールとは個々のDBに対するアクセス、上書きの権限が与えられているものです。(ざっくり言えば権限の管理ができるもの)  
もっと簡単に言うと、**ロールはユーザのこと**だと思って大丈夫です。  
以下ややこしいのでロールのことをユーザと記述しながら説明します。  

```
 $ sudo passwd postgres
```
パスワードは2回聞かれます。一応ここでは'postgres'に統一しておきましょう。  
また、変えたくなったら上記のコマンド使って変えることも可能です。  
ちなみに、このpostgresユーザは親ユーザとなります。  
親ユーザとは**全ての権限を持つルート権限保持者**のことです。~~postgresは神ユーザなのだ！！！！！~~  

それではpostgreユーザにログインします。
```
 $ su - postgre
```
先ほど設定したパスワードを入力して○○○@vagrant-ubuntu-trustyの○○○がpostgresになってたらログイン成功！  

## ユーザの作成、DBの作成
postgresスーパーユーザを使ってDB管理するのもできるのですが、セキュリティ上あまりよろしくないのでユーザを新たに作ります。  
```
 $ createuser develop17 
```
develop17・・・開発班の番号が17だったからという単純さ・・・・。  
~~ネーミングセンスについては何も言わないでくれえ・・・( ;∀;)~~  

このユーザにログインできるようにするため、パスワードも与えます。
```
 psql -c "alter user develop17 with password 'develop17'"
```

DBも作っちゃいます。
```
 $ createdb dw2018db -O develop17
```
dw2018dbのオーナーはdevelop17ユーザです。見たら分かりますね・・・。  


とりあえずここでDB作成までの手順は終わりですが、postgreユーザから以外もdeveop17ユーザにログインできる方法がまだ曖昧なのでまとめきれてなかったりします。  
どこのサイトか忘れてしまったけど書いてあったのは、
```
 $ sudo vi /etc/postgresql/9.4/main/pg_hba.conf
```
でconfファイルを開き、86行目あたりに
```
 local   all             develop17                               md5
```
を記述してrestartするやり方です。  
ただ、これは試しましたがダメでした。  
~~どうやったらいいんだろうね、教えてエロい人。~~

## 参考にしたサイト
* [PostgreSQL : インストール](https://www.server-world.info/query?os=Ubuntu_16.04&p=postgresql)
* [UbuntuでPostgreSQLをインストールからリモートアクセスまでの手順](http://qiita.com/ibara1454/items/40ce2d82926f48cf02bc)
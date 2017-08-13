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
ちなみにこのコマンド、スーパユーザとcreaterole権限をもつユーザしか扱えません。  

ubuntuのユーザも作りましょう。こいつに切り替えて作業が行えるのです。  
まず、ubuntuの管理者ユーザであるvagrantに切り替えます。  
```
$ su - vagrant
```
そして、ログインできたら開発用ユーザを作りましょう。  
```
 $ sudo adduser develop17
```
ちなみに、基本的にパスワードを設定するだけで大丈夫なので、最初に２回ほどパスワード入力させるところがありますが、そこ入力し終わったら全部エンターで。  
ああ、エンターを５回ほど押してもらった後にIs the information correct?と聞かれるので、Yを入力して下さいな。  
ちなみに、useraddコマンドでユーザを追加する方法もあるけど、ホームディレクトリが作られないのでこのやり方は紹介しません。  

postgresユーザに切り替えてDBも作っちゃいます。
```
 $ createdb dw2018db -O develop17
```
dw2018dbのオーナーはdevelop17ユーザです。見たら分かりますね・・・。  

DB自体は作成後、デフォではどこのユーザからもアクセスできてしまうというセキュリティゆっるゆるの状態です。  
なので、権限を一旦全て削除します。  
```
 $ psql -c "revoke connect on database dw2018db from public"
```
dw2018dbに入ってもらってrevoke~publicを実行してもらってもいいのですがそんなん面倒臭いのでシェル上で。  


全て権限を削除してしまいましたが、このままだとスーパユーザから以外のユーザで入ることができなくなってしまいます。  
なので、　develop17ユーザのみの権限を許可しましょう！  
```
 $ psql -c "grant connect on database dw2018db to develop17"
```

ここで環境構築は終わりです。お疲れ様でした！

## 参考にしたサイト
* [PostgreSQL : インストール](https://www.server-world.info/query?os=Ubuntu_16.04&p=postgresql)
* [UbuntuでPostgreSQLをインストールからリモートアクセスまでの手順](http://qiita.com/ibara1454/items/40ce2d82926f48cf02bc)
* [権限の削除](https://www.dbonline.jp/postgresql/role/index4.html)←┓
* [権限の追加](https://www.dbonline.jp/postgresql/role/index3.html)←┻　cmdで作業してるが、とても分かりやすい説明だったので
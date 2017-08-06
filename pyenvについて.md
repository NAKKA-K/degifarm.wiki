## pyenvってなに？
ざっくり言うと**Pythonの環境を複数管理できる**もの。  
そもそもPythonの環境には２系と3系というものがあり(バージョンでいう2.7.Xや3.5.Xなどのこと)、その2つには全く互換性がない。  
デフォルトを2系にしている場合、３系を使いたくなった時にいちいちexportさせるために設定ファイルを編集するのめんどくさーいってなった時に使えるのがpyenv。  

## pyenvを使えるようにしよう
まずはgit cloneする。下のコマンドをコピペしてOK。 

         
```
 $ git clone https://github.com/yyuu/pyenv.git ~/.pyenv
```  



そして何も考えずに~/.bash_profileに下のコードを書き込むんだ。(詳しくはここ見て欲しい→[bashの設定ファイルについて](https://github.com/NAKKA-K/dw2018_server/wiki/bash%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6))  
なかったら新しく.bash_profileを生成してコピペして保存。  

```
 export PYENV_ROOT=$HOME/.pyenv  
 export PATH=$PYENV_ROOT/bin:$PATH  
 eval "$(pyenv init -)"
```  
　　
## pythonのインストール
pythonのバージョンについては今回は3.5.0をインストールする形にしよか。  
というわけで次に書かれてるコマンドを実行させちゃってください！  

```
 $ pyenv install 3.5.0
```

## pyenvのバージョン選択の種類について
pyenvのバージョン切り替えの前に種類について大まかに説明します。

バージョン選択する際に優先度もあるので注意！  

*1. pyenv shellで設定されるPYENV_VERSION環境変数。シェル上で一時的に使うときに。*   
 
*2. pyenv localで設定できる、カレントディレクトリにある.python-versionファイル。カレントディレクトリ(以下も適用されちゃうよ)の設定を変えたい時に。*
  
*3. pyenv global で設定できる~/.pyenv/versionファイル。デフォルトのpythonを変えたい時に。*  

*4. 全て該当しなければsystem(2.7.X)のpythonが適用される。*  

**shell>local>global**という優先度になる。  

で、ここからは実際に私がハマったことのある罠をご紹介。  
内容は**globalに切り替えられない**という罠。で、さっき挙げた通りの優先度で考えてみよう。  

もしカレントディレクトリに.python-versionファイルがいた場合。この時、優先度の高いlocalが実行されるわけで。  
で、.python-versonの中身がsystem(2.7.X)になっていたら・・・・globalで3.5.0を設定しようとしても設定できない罠にかかるのダ！！！  
多分私無意識にカレントディレクトリでlocal実行させて.python-versionファイル生成させちゃってたんだろなーと今になってしみじみ。  
というわけで、もしこの罠にかかってしまったら**python-versionファイルをrm**しちゃいましょう！！！  

以上がクソ雑魚ワイがかかった罠です。  

## pythonのバージョンの切り替え
種類を踏まえた上で切り替えするのは簡単！  
今回の開発のデフォは3系なので3.5.0をglobalとして設定しちゃいましょう。  

```
 $ pyenv global 3.5.0
```  

を実行するとシステム全体に適用されます！  
もし、２系に戻したいってなった時は、  

```
 $ pyenv global system
```  

で戻ります！確認方法は、  

```
 $ pyenv versions
```  

で、***のついてる方が今適用されてるpythonのバージョン**ということが分かります！！！  

これで環境構築は終わりです。お疲れ様でした！  

## 参考にしたサイト
* [pyenvとvirtualenvで環境構築](http://qiita.com/Kodaira_/items/feadfef9add468e3a85b)  
* [pyenv globalで切り替わらない！](http://qiita.com/1234224576/items/11ad3509fe4b0a9a33ed)
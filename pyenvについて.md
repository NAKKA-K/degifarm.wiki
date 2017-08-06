## pyenvってなに？
ざっくり言うと、Pythonの環境を複数管理できるもの。  
そもそもPythonの環境には２系と3系というものがあり(バージョンでいう2.7.Xや3.5.Xなどのこと)、その2つには全く互換性がない。  
デフォルトを2系にしている場合、３系を使いたくなった時にいちいちexportさせるために設定ファイルを編集するのめんどくさーいってなった時に使えるのがpyenv。  

## pyenvを使えるようにしよう
まずはgit cloneする。下のコマンドをコピペしてOK。          
`$ git clone https://github.com/yyuu/pyenv.git ~/.pyenv`  
実行したらホームディレクトリ上に`.pyenv`がcloneされる。ホームディレクトリに行くには`$ cd ~/`を実行させ、ディレクトリを移動させてからそこで`$ ls -a`を実行させたら確認できる。  
`.pyenv`がなかったらもう一度コピペして実行だ！  

そして何も考えずに~/.bash_profileに下のコードを書き込むんだ。(詳しくはここ見て。→[bashの設定ファイルについて](https://github.com/NAKKA-K/dw2018_server/wiki/bash%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6))  
なかったら新しく.bash_profileを生成する。
ホームディレクトリで`$ vim .bash_profile`を実行させて、コピペしたあとは:wqで。  
vimが苦手な人は`$ gedit .bash_profile`で出てくるエディタにコピペで。右上に保存するボタンもあるから押したら保存できる。~~(しかしgeditは外道！！！！！)~~
>export PYENV_ROOT=$HOME/.pyenv  
>export PATH=$PYENV_ROOT/bin:$PATH  
>eval "$(pyenv init -)"　　
　　
## pythonのインストール

(まだ書きかけ)  

## pyenvのバージョン選択の種類について
ここからは環境構築が終わっている前提での話になるので、終わってない人はスルーしてもOKです！  

バージョン選択する際に優先度もあるので注意！  
１、pyenv shellで設定されるPYENV_VERSION環境変数。シェル上で一時的に使うときに。  
２、pyenv localで設定できる、カレントディレクトリにある.python-versionファイル。カレントディレクトリ(以下も)の設定を変えたい時に。  
３、pyenv global で設定できる~/.pyenv/versionファイル。デフォルトのpythonを変えたい時に。  
４、全て該当しなければsystem(2.7.X)のpythonが適用される。  
で、shell>local>globalという優先度になる。  

で、ここからは実際に私がハマったことのある罠をご紹介。  
内容はglobalに切り替えられないという罠。で、さっき挙げた通りの優先度で考えてみよう。  
もしカレントディレクトリに.python-versionファイルがいた場合。この時、優先度の高いlocalが実行されるわけで。  
で、.python-versonの中身がsystem(2.7.X)になっていたら・・・・globalで3.5.0を設定しようとしても設定できない罠にかかるのダ！！！  
多分私無意識にカレントディレクトリでlocal実行させて.python-versionファイル生成させちゃってたんだろなーと今になってしみじみ。  
というわけで、もしこの罠にかかってしまったら.python-versionファイルをrmしちゃいましょう！！！  
以上がクソ雑魚ワイがかかった罠です。
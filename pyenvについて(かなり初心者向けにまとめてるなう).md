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
ホームディレクトリで`$ vim .bash_profile`を実行させて、コピペしたあとは:wqで。  
vimが苦手な人は`$ gedit .bash_profile`で出てくるエディタにコピペで。右上に保存するボタンもあるから押したら保存できる。~~(しかしgeditは外道！！！！！)~~
>export PYENV_ROOT=$HOME/.pyenv  
>export PATH=$PYENV_ROOT/bin:$PATH  
>eval "$(pyenv init -)"　　
　　
## pythonのインストール
では、bashを再起動しよう。

(まだ書きかけ)
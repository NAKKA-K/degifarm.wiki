## pyenvってなに？
ざっくり言うと、Pythonの環境を複数管理できるもの。  
そもそもPythonには２系と3系というものがあり、その2つには全く互換性がない。  
デフォルトを2系にしている場合、３系を使いたくなった時にいちいちexportさせて編集するのめんどくさーいってなった時に使えるのがpyenv。  
  
  
## pyenvを使えるようにしよう
まずはgit cloneする。下のコマンドをコピペしてOK。          
`$ git clone https://github.com/yyuu/pyenv.git ~/.pyenv`  
実行したらホームディレクトリ上に`.pyenv`がcloneされる。ホームディレクトリに行くには`$ cd ~/`でそこで`$ ls -a`を実行させたら確認できる。  
`.pyenv`がなかったらもう一度コピペして実行だ！  
そして何も考えずに~/bash_profileに下のコードを書き込むんだ。(詳しくはここ見て。→.bashrc, .bash_profileについて：[本当に正しい .bashrc と .bash_profile の使い分け](http://qiita.com/magicant/items/d3bb7ea1192e63fba850))  
ホームディレクトリで`$ vim .bash_profile`を実行させて、コピペしたあとは:wqで。  
vimが苦手な人は`$ gedit .bash_profile`で出てくるエディタにコピペで。(しかしgeditは外道！！！！！)
>export PYENV_ROOT=$HOME/.pyenv  
>export PATH=$PYENV_ROOT/bin:$PATH  
>eval "$(pyenv init -)"　　
　　

一応bashの設定ファイルの動きとしてここで大まかに説明しとく  
.profile→.bash_profile→.bashrcという順序で呼び出されて(まだあるけど今回はよく使う設定ファイルの順序だけ)、.profileが.bashrcを制御するファイルだと思っていい。  
で、万が一.profileファイルがなかった場合、.profileに.bashrcを呼び出すためのシェルを書かないといけなくなってめんどくさいので今回は勝手に呼び出される.bash_profileに書いちゃいます。(勝手にとか言っちゃったけど、.bash_profileはログイン時に呼び出される設定ファイル)  

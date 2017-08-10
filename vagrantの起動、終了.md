## box毎の初回作業時のみ
任意のディレクトリに移動してGitBashを開き

    $ vagrant init 仮想マシン名 dw2018_server

とすると、そのディレクトリにVagrantfileが作成される。

## 作業開始時
Vagrantfileのあるディレクトリに移動して、GitBashを開き  

    $ vagrant up
    $ vagrant ssh

で仮想環境に入って作業開始  


## 作業終了時
仮想環境の中でターミナルを開き  

    $ exit
  
で仮想環境から出て、開いているGitBashで  

    $ vagrant halt

とすることでvagrantを終了させることができる  
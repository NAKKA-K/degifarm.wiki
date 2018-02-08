## vagrantの起動、終了
### box毎の初回作業時のみ
任意のディレクトリに移動してGitBashを開き

    $ vagrant init dw2018_server

とすると、そのディレクトリにVagrantfileが作成される。

### 作業開始時
Vagrantfileのあるディレクトリに移動して、GitBashを開き  

    $ vagrant up
    $ vagrant ssh

で仮想環境に入って作業開始  


### 作業終了時
仮想環境の中でターミナルを開き  

    $ exit
  
で仮想環境から出て、開いているGitBashで  

    $ vagrant halt

とすることでvagrantを終了させることができる  


## vagrantでよく出るエラー
### 知っている原因のリスト

- Vagrantfileを書き換えたときに、構文エラー等を起こしている
- ポートフォワードの設定などが、セキュリティソフトに弾かれている
- Virtualboxが起動しない場合(Windowsのアップデートにより起動しない問題が多発中)
- github等につながらない場合、ネットワークが死んでいるので`vagrant reload`する

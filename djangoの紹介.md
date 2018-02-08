# Django
## Description
Djangoというのはpythonを元にしたフレームワークの1つである。
webアプリケーションを作成するにあたって、コストを下げ、質を上げることができる。

フレームワークというと、RubyのRubyOnRailsが有名だが、それのPython版だと思ってくれればいい。
はっきりと暴論的に言うと、PythonやRubyが使えなくともDjangoやRubyOnRailsは使えると言える。
もちろん言語が使えたほうが良いに決まっているが、使えなくてもできなくはないのだ。


## Install
インストール方法はいたって簡単。
pythonとpipがインストールされている状態で

    $ pip install django

と打つだけでインストールできる。

pipコマンドに関しては、'python3.4'以上からは初期で入っているとのこと。
それ以外に関しての説明は省く。


## Start project
新しいプロジェクトを始める方法も簡単だ。
プロジェクトフォルダを作りたい場所に移動して、

    $ django-admin startproject プロジェクト名

とすれば、プロジェクト名と同じディレクトリが作成され、プロジェクトのツリーが自動生成される。  
最初の構成はこんな感じだ。  

![startproject直後のツリー構造](https://github.com/NAKKA-K/dw2018_server/wiki/images/django_start.JPG)


## Start app
前項でプロジェクトを作成した後はアプリを作成する必要がある。
プロジェクトフォルダの中に移動して、

    $ python manage.py startapp アプリ名

とすれば、アプリ名と同じディレクトリが作成され、アプリのツリーが自動生成される。

そして次に、作成したアプリをプロジェクトに登録する必要がある。
[プロジェクト名/setting.py]の中身を書き換える。

    INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'アプリ名', #追加した行
    ]

とすれば、アプリの登録が完了する。


## Test the test server
開発途中にテスト用のサーバが必要だろう。
djangoでは、テスト用のサーバを簡単に立てることができる。

    $ python manage.py runserver 0.0.0.0:8000

とすることで、ブラウザから`localhost:8000`か`127.0.0.1:8000`でアクセスできる。
0.0.0.0の部分はIPだが、これは自分のIPを使用する意味だと思われる。
vagrantでサーバーを稼働する場合は`0.0.0.0`で稼働する必要がある。
しかし、直接IPを指定した場合だと正常にアクセスできないのはよくわからない。
8000の部分はポート番号なので、ポートフォワードで設定している値などがあればそれを。

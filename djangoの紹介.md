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

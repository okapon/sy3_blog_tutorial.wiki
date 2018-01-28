# Symfony ブログチュートリアル

Symfonyのバージョン Symfony3.4.x

動作検証環境
Max OSX
PHP: 7.1.13
MySQL: 5.6

1. Symfonyのインストールと設定

PHPとcomposer、MySQLは事前にインストールしてください。

Symfony 3.4 の場合 symfony-installer も利用できますが、Symfony4系では利用できなくなることからcomposerを使ったインストールをおすすめします。

```
composer create-project symfony/framework-standard-edition symfony_blog_tutorial "3.4.*"
```

インストール時にいくつか質問を聞かれますが、基本的にデフォルトのまま全部Enterでかまいませんが、Mysqlのユーザー名パスワードは必要があればご自身の環境に合うように適宜変更してください。

Symfonyをphpビルトインwebサーバーで立ち上げます

```
bin/console server:start
```

http://127.0.0.1:8000/ にアクセスしてみて wellcomeページが表示されればインストールは成功です。


念のためマシンのSymfonyの動作環境が整っているか確認します。

```
$ cd symfony_blog_tutorial
$ bin/symfony_requirements

Symfony Requirements Checker
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

> PHP is using the following php.ini file:
  /Users/y.okada/.php/7.1.13/etc/php.ini

> Checking Symfony requirements:
  ............................................


 [OK]
 Your system is ready to run Symfony projects


Note  The command console could use a different php.ini file
~~~~  than the one used with your web server. To be on the
      safe side, please check the requirements from your web
      server using the web/config.php script.
```

OKと表示されていればひとまず動作させるのは問題はないでしょう。

以下のURLにアクセスすることでも確認ができます。
http://127.0.0.1:8000/config.php

## 2. ページの作成

インストールした時点で既に `src/AppBundle/Controller/DefaultController.php` というファイルがありますが、
さきほど表示されていたwelcomeページのコントローラがまさにこのファイルです。

```php

<?php

namespace AppBundle\Controller;

use Sensio\Bundle\FrameworkExtraBundle\Configuration\Route;
use Symfony\Bundle\FrameworkBundle\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;

class DefaultController extends Controller
{
    /**
     * @Route("/", name="homepage")
     */
    public function indexAction(Request $request)
    {
        return $this->render('default/index.html.twig', [
            'base_dir' => realpath($this->getParameter('kernel.project_dir')).DIRECTORY_SEPARATOR,
        ]);
    }
}
```

Symfonyではルーティングは設定はデフォルトでコントローラ内にアノテーションで記述します。アノテーションとは `@Route(....)` と記述されている部分で、この場合 http://127.0.0.1:8000/ にアクセスすると `indexAction()` を実行するように、URLとアクションのマッピング行っています。

では、早速ブログ作成のためのブログコントローラーとそのページを作成してみましょう。

コントローラー
`ｓｒｃ/AppBundle/Controller/BlogController.php`

```php
<?php

namespace AppBundle\Controller;

use Sensio\Bundle\FrameworkExtraBundle\Configuration\Route;
use Symfony\Bundle\FrameworkBundle\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;

/**
 * @Route("/blog")
 */
class BlogController extends Controller
{
    /**
     * @Route("/")
     */
    public function indexAction(Request $request)
    {
        return $this->render('blog/index.html.twig');
    }
}
```

テンプレートを作成します。
`app/Resources/views/blog/index.html.twig`

```twig
<h1>Blog posts</h1>
```

http://127.0.0.1:8000/blog/ へアクセスしてみると「Blog posts」とタイトルが表示されているでしょう。

## 3. エンティティ(モデル)の作成

多くのMVCフレームワークではモデルと呼ばれることが多いですが、Symfonyではモデルのとは区別してエンティティと呼びます。
エンティティとはデータを保持した普通のクラスです。

この章ではエンティティを作成して、データベースからデータを取ってきて画面に表示することろまでやってみましょう。

エンティティを生成するコマンドを実行します。

```
$ bin/console generate:doctrine:entity --entity=AppBundle:Post --fields="title:string(255) content:text createdAt:datetime updatedAt:datetime"
```

`generate:doctrine:entity` コマンド自体は対話的にエンティティ名やプロパティの指定を行えるのですが、今回は全部指定してあるので、全部Enterを押して進めてください。

エンティティとリポジトリというファイルが自動生成されているはずです。

* `src/AppBundle/Entity/Post.php`
* `src/AppBundle/Repository/PostRepository.php`

### データベース&テーブル作成
MySQLの設定とparameters.ymlの設定・権限がうまくいっていれば、下記コマンドでデータベースとテーブルを作成することができます。

```
$ bin/console doctrine:database:create
Created database `symfony` for connection named default

$ php bin/console doctrine:schema:create
ATTENTION: This operation should not be executed in a production environment.

Creating database schema...
Database schema created successfully!
```

コントローラー

```php
    /**
     * @Route("/")
     */
    public function indexAction(Request $request)
    {
        $em = $this->getDoctrine()->getManager();
        $posts = $em->getRepository('AppBundle:Post')->findAll();

        return $this->render('blog/index.html.twig', [
            'posts' => $posts,
        ]);
    }
```

テンプレート

```twig
<h1>Blog posts</h1>
{% if posts | length > 0 %}
  <table class="table" border="1">
    <thead>
    <tr>
      <td>ID</td>
      <td>タイトル</td>
      <td>作成日</td>
    </tr>
    </thead>
    <tbody>
      {# posts配列をループして、投稿記事の情報を表示 #}
      {% for post in posts %}
        <tr>
          <td><a href="#">{{ post.id }}</a></td>
          <td>{{ post.title }}</td>
          <td>{{ post.createdAt|date('Y/m/d H:i') }}</td>
        </tr>
      {% endfor %}
    </tbody>
  </table>
{% else %}
  <p>No Posts</p>
{% endif %}
```

データベースにデータが入っていないので「No Posts」と表示されると思います。 それではデータベースにデータを入れてみます。

```
mysql> INSERT INTO Post (title, content, createdAt, updatedAt) values ('初めての投稿', '初めての投稿です。', NOW(), NOW());
```

再度アクセスすると追加した記事が表示されます。


# 4. 記事詳細ページの作成

続いて個別記事の詳細ページを作ります。

コントローラー

```php

class BlogController extends Controller
{
    // ...

    /**
     * @Route("/{id}")
     */
    public function showAction($id)
    {
        $em = $this->getDoctrine()->getManager();
        $post = $em->getRepository('AppBundle:Post')->find($id);

        if (!$post) {
            throw $this->createNotFoundException('The post does not exist');
        }

        return $this->render('blog/show.html.twig', ['post' => $post]);
    }
}
```

テンプレート

`app/Resources/views/blog/show.html.twig`

```
<h1>{{ post.title }}</h1>
<p><small>Created: {{ post.createdAt|date('Y/m/d H:i') }}</small></p>
<p>{{ post.content|nl2br }}</p>
```

以下のURLにアクセスしてみます。

http://127.0.0.1:8000/blog/1

記事の詳細が表示されます。

## 5. ページをリンクで結ぶ

記事一覧ページと記事詳細ページをリンクでつなぎます。

コントローラーの `@Route` アノテーションにname属性を付けて、テンプレートにリンクを記述します。

コントローラー

```php

class BlogController extends Controller
{
    /**
     * @Route("/", name="blog_index")
     */
    public function indexAction()
    // ...

    /**
     * @Route("/{id}", name="blog_show")
     */
    public function showAction($id)
    // ...
```

テンプレート(一覧)

```twig
      {% for post in posts %}
        <tr>
          {# 詳細ページにリンク #}
          <td><a href="{{ path('blog_show', {id: post.id}) }}">{{ post.id }}</a></td>
          <td>{{ post.title }}</td>
          <td>{{ post.createdAt|date('Y/m/d H:i') }}</td>
        </tr>
```

テンプレート(詳細)

```twig
<h1>{{ post.title }}</h1>
<p><small>Created: {{ post.createdAt|date('Y/m/d H:i') }}</small></p>
<p>{{ post.content|nl2br }}</p>
{# 戻るリンクを追加 #}
<p><a href="{{ path('blog_index') }}">一覧に戻る</a></p>
```


`@Route` アノテーションにname属性を付けることで、ルートに対して名前をつけることができます。そして付けたルート名を利用してテンプレート内でリンクを張る事ができます。 

name属性を付けなくても、app_[コントローラー名]_[アクション名] というルート名が自動で割り当てられるます。上記コントローラーのアクションの場合　`app_blog_index` と `app_blog_show` になります 。

自動の割当のRute名を利用してもよいですが、　`app_xxxx_xxxx` という名前は冗長ですし、自分で簡素な名前を付けたほうが良いでしょう。
 
コントローラーにルーティングを書くのは一覧性が良くないのでは？

と思う方もいるかもしれません。ですが、Symfonyにはルート一覧を表示するコマンドがあります`bin/console debug:router を実行してみて下さい。 現在アプリケーションで有効になっているルーティング情報を見ることができます。

```
$ php bin/console debug:router
 -------------------------- -------- -------- ------ -----------------------------------
  Name                       Method   Scheme   Host   Path
 -------------------------- -------- -------- ------ -----------------------------------
  _wdt                       ANY      ANY      ANY    /_wdt/{token}
  _profiler_home             ANY      ANY      ANY    /_profiler/
  _profiler_search           ANY      ANY      ANY    /_profiler/search
  _profiler_search_bar       ANY      ANY      ANY    /_profiler/search_bar
  _profiler_phpinfo          ANY      ANY      ANY    /_profiler/phpinfo
  _profiler_search_results   ANY      ANY      ANY    /_profiler/{token}/search/results
  _profiler_open_file        ANY      ANY      ANY    /_profiler/open
  _profiler                  ANY      ANY      ANY    /_profiler/{token}
  _profiler_router           ANY      ANY      ANY    /_profiler/{token}/router
  _profiler_exception        ANY      ANY      ANY    /_profiler/{token}/exception
  _profiler_exception_css    ANY      ANY      ANY    /_profiler/{token}/exception.css
  _twig_error_test           ANY      ANY      ANY    /_error/{code}.{_format}
  blog_index                 ANY      ANY      ANY    /blog/
  blog_show                  ANY      ANY      ANY    /blog/{id}
  homepage                   ANY      ANY      ANY    /
 -------------------------- -------- -------- ------ -----------------------------------
```

※ _wdtや_profiler と追加した記憶のないルートが表示されているまが、WEBデバッグツールバーとプロファイラーのルートで開発を便利にするためのものですが、ここでは気にしなくて大丈夫です。

## 6. テンプレートの継承

symfonyで使われているテンプレートエンジンであるtwigはPHPのクラスと同様に継承をサポートしています。

ヘッダー等を共通で使いまわす部分を親のベーステンプレートに記述し、各ページはそれを継承してコンテンツ部分だけを上書きして使います。

ここではついでにbootstarap4も導入してみます。

まず、base.html.twigを作成。既にデフォルト生成されているものがあるため上書き修正してください。

`app/Resources/views/base.html.twig`

```twig

<!doctype html>
<html>
<head>
  <meta charset=utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
  <script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>

  <title>{% block title %}{{ block('page_title') }} - Symfony Blog{% endblock title %}</title>
</head>
<body>
  <header class="navbar navbar-dark bg-primary">
    <div class="container">
      <h1 class="navbar-brand">Symfony Blog</h1>
    </div>
  </header>
  <div class="container">
    <div class="row">
      <h2>{% block page_title %}{% endblock page_title %}</h2>
    </div>

    {% block content %}{% endblock content %}

    <footer>
      <p>&copy; 2018 日本Symfonyユーザー会</p>
    </footer>
  </div>
</body>
</html>
```

こちらがベースのテンプレートとなります。`{% block page_title %}`　と `{% block content %}` を用意し個別のページごとにこれらのブロックを上書きします。

これまでの章で作った `index.html.twig` と `show.html.twig` を実際に修正していきます。

さきほど記述していたHTMLタグを `{% block content %}` で囲むようにします。 その際ですが、`<h1>` タグは消して 代わりに `{% block page_title %}Blog Posts{% enfblock %}` を定義します。

`app/Resources/views/blog/index.html.twig`

```twig
{% extends 'base.html.twig' %}

{% block page_title %}Blog posts{% endblock %}

{% block content %}
  <div class="row">
    {% if posts | length > 0 %}
      <table class="table table-bordered">
        <thead>
        <tr>
          <td>ID</td>
          <td>タイトル</td>
          <td>作成日</td>
        </tr>
        </thead>
        <tbody>
          {# posts配列をループして、投稿記事の情報を表示 #}
          {% for post in posts %}
            <tr>
              <td><a href="{{ path('blog_show', {id: post.id}) }}">{{ post.id }}</a></td>
              <td>{{ post.title }}</td>
              <td>{{ post.createdAt|date('Y/m/d H:i') }}</td>
            </tr>
          {% endfor %}
        </tbody>
      </table>
    {% else %}
      <p>No Posts</p>
    {% endif %}
  </div>
{% endblock %}
```

`app/Resources/views/blog/show.html.twig`

```twig
{% extends 'base.html.twig' %}

{% block page_title %}{{ post.title }}{% endblock %}

{% block content %}
  <div class="row">
    <dl>
      <dt>作成日</dt>
      <dd><small>{{  post.createdAt|date('Y/m/d H:i') }}</small></dd>
      <dt>内容</dt>
      <dd>{{ post.content|nl2br }}</dd>
    </dl>
  </div>
  <div class="row">
    <a href="{{ path('blog_index') }}" class="btn btn-light">一覧に戻る</a>
  </div>
{% endblock %}
```

ページを表示してみるとbootstrapのスタイルが当たってきれいに表示されました。

テンプレートの継承を用いることでを用意することでcssやjsの読み込みなど共通に記述したい内容を1つのテンプレートにまとめることができました。


## 7. 記事の新規作成ページ
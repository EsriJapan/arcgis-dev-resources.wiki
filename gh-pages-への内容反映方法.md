[ページの更新方法](https://github.com/EsriJapan/arcgis-dev-resources/wiki/%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E6%9B%B4%E6%96%B0%E6%96%B9%E6%B3%95)をもとに、*.mdファイルへ修正内容や新規ページを作成しましたが、それをWeb上のページに反映するためには、次の手段が必要です。</br>このリポジトリのブランチには”gh-pages”があるので、ここへmasterの内容を反映すると、Web ページにも内容が反映されます。

Webページへの反映手順は次の通りです。
1. ローカルリポジトリにgh-pagesのブランチがチェックアウトされており最新を保っていることを確認する
1. Esri Japan のマスターを自分のアカウントにフォークしている場合は、自分のリポジトリのgh-pagesブランチに内容を反映すること
1. フォークしているリポジトリから、Esri japanのgh-pagesへプルリクエストをかけること
1. (管理者がマージする)

■ローカルリポジトリにgh-pagesのブランチがチェックアウトされており最新を保っていることを確認する

ローカルのブランチを確認する
```
$ git branch
　master
```

リモートブランチを確認する
```
$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/gh-pages
  remotes/origin/master
  remotes/upstream/gh-pages #これはないかも?
  remotes/upstream/master #これはないかも?
```

gh-pages用のローカルブランチを作成する(-bは作成次第移動)
```
$ git checkout -b myghpages remotes/origin/gh-pages
$ git branch
  master
* myghpages
```
※ただの移動は git checkout "ブランチ名"

ローカルのmasterとマージする
```
$ git merge master
・・・
#いつものadd/commitはなにもないはずです
$ git add .
ej2238@ej000878 MINGW64 /d/workspace/ejresources/arcgis-dev-resources (myghpages)
$ git commit -m"update resources"
On branch myghpages
Your branch is ahead of 'origin/gh-pages' by 241 commits.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean
```

■Esri Japan のマスターを自分のアカウントにフォークしている場合は、自分のリポジトリのgh-pagesブランチに内容を反映すること

```
$ git push origin master:gh-pages
fatal: HttpRequestException encountered.
   ▒▒▒̗v▒▒▒̑▒▒M▒▒▒ɃG▒▒▒[▒▒▒▒▒▒▒▒▒܂▒▒▒▒B
Username for 'https://github.com': wakanasato
Total 0 (delta 0), reused 0 (delta 0)
To https://github.com/wakanasato/arcgis-dev-resources.git
   2fcc7df..37ab30e  master -> gh-pages
```
■フォークしているリポジトリから、Esri japanのgh-pagesへプルリクエストをかける

いつも通りGUIからEsrijapan　GitHub へリクエストする
//追記2019/07/03
プルリクエストが表示されない場合はマージ元とマージ先のリポジトリを確認する

管理者はマージする

※更新内容が反映されない場合は、ブラウザのキャッシュを削除します。

参考URL
* [リモートのgitブランチをローカルにチェックアウトする](https://www.setoya-blog.com/entry/2012/11/04/132746)
* [ブランチを指定して git push する方法](http://www-creators.com/archives/5206)
* [Git で不要になったローカルブランチ・リモートブランチを削除する方法](https://qiita.com/iorionda/items/c7e0aca399371068a9b8)
* [git branchメモ - ローカルやリモートのブランチ一覧を見る。リモートブランチ（追跡ブランチ）の情報を更新する(オプション-r、-a)](http://tweeeety.hateblo.jp/entry/2014/10/23/232844)
* [Keeping gh pages up to date with master](https://github.com/KirstieJane/STEMMRoleModels/wiki/Keeping-gh-pages-up-to-date-with-master)



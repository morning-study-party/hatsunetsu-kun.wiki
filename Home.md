## ローカルで作業環境を整える
**1. リポジトリをクローンする**
```
$ git clone https://github.com/morning-study-party/hatsunetsu-kun.git
```

**2. gemをインストールする**
```
$ bundle install
```

**3. webpackerの追加**
```
rails webpacker:install
```

**4. DBのセットアップ**
```
$ bundle exec rails db:setup
$ bundle exec rails server
```

## 開発手順
**1. issueを作成する**

**2. ローカルで作業ブランチを切る**

* ブランチ名の末尾に_#issue番号を付与する。
* git checkout -b 新規ブランチ名_#issue番号

**3. 適宜コミットする**

> * コミットメッセージの先頭にはprefixを付与する
> > * feat: 新しい機能
> > * fix: バグの修正
> > * docs: ドキュメントのみの変更
> > * style: 空白、フォーマット、セミコロン追加など
> > * refactor: 仕様に影響がないコード改善(リファクタ)
> > * perf: パフォーマンス向上関連
> > * test: テスト関連
> > * chore: ビルド、補助ツール、ライブラリ関連
> > * コミットメッセージの末尾には#issue番号を付与する
> > * ``git commit -m "prefix: コミットメッセージ #issue番号"``

**4. pushする**

**5. プルリクエストを作成する**
> コメント欄に変更内容を記載する
> コメント欄にclose #issue番号と書いて、merge時に対応するissueをクローズさせる
> merge時には、リモートの作業ブランチは削除する

**6. ローカルでpullする**
> * ``git checkout main → git pull``

**7. ローカルで作業ブランチを削除する**

> * git branch -d 作業ブランチ名

## テーブル設計について

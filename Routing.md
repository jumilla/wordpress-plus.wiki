# Routing

- wp-activate.php
- wp-signup.php
  - インストール時に使われる？

- wp-cron.php
  - 定期処理の起動。
  - artisanコマンドを用意すれば不要。

- wp-links-opml.php
  - リンクのエクスポート
  - インポートもある？

- wp-login.php
  - 管理画面へのログイン

- wp-mail.php
  - メールによるブログ投稿

- wp-trackback.php
  - トラックバック受付

- [POST]xmlrpc.php
  - XMLRPCによる投稿？

- パーマリンク設定ごとのルーティング
  - デフォルト	http://localhost:8000/?p=123
  - 日付と投稿名	http://localhost:8000/index.php/2015/06/07/sample-post/
  - 月と投稿名	http://localhost:8000/index.php/2015/06/sample-post/
  - 数字ベース	http://localhost:8000/index.php/archives/123
  - 投稿名	http://localhost:8000/index.php/sample-post/
  - カスタム構造	http://localhost:8000

## White page

- wp-blog-header.php
- wp-comments-post.php
- wp-load.php

- wp-config.php
  - データベース接続失敗時は、「データベース接続エラー」と表示される。

- wp-settings.php
  - PHP実行時エラーが出力される。
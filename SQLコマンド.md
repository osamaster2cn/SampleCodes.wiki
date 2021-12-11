-- MySQLコマンド
``` 
-- サーバ起動
mysql.server start

-- サーバ停止
mysql.server stop

-- ログイン
mysql -u [ユーザー名] -p [パスワード]
mysql -u root -ppassword

-- 設定の反映
FLUSH PRIVILEGES;

-- データベース一覧
SHOW DATABASES;

USE データベース名

-- データベース定義の表示
SHOW CREATE TABLE tbl_name;

-- ヘッダー付きcsvファイル出力　
SELECT 'カラム名' UNION
SELECT * FROM テーブル名
INTO OUTFILE 'csvファイル出力先'
  FIELDS TERMINATED BY ','
  OPTIONALLY ENCLOSED BY '"';

```

## MySQL インストール時の参考資料
[【Mac】HomebrewでMySQLをインストールする方法](https://chiritsumo-blog.com/mac-mysql-install/)

[[MySQL] ERROR 1045 (28000): Access denied for user ‘root’@’localhost’](https://blog.kuromusubi.com/develop/language/mysql/20180730-access-
denied-root)

[Sequel ProでMySQLにログインできない](https://qiita.com/ysk1o/items/7f0ca12ced72363f9448)

[MySQLのselect結果をコマンドライン上でカンマ区切りとかに](https://ryoff.hatenablog.com/entry/2013/01/07/145917)

## MySQL エラー対処
[MySQLでCSV出力しようとしたら --secure-file-priv option のエラーになった](https://qiita.com/kiyodori/items/7281a5bdcfbcbbe03c68)
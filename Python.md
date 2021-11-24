# 基本
```
バージョン確認
python --version

対話モードで起動する
python

対話モードクリア
import os
ret = os.system('clear')

ファイル名での実行
python ファイル名.py

pythonは改行が文の区切り
>>> str = "Hello, Python"
>>> print (str)
Hello, Python

# コメント

エンコーディング指定
# coding: shift_jis
# coding: utf8

```

# 文字列
```
"文字列"
'文字列'

# 改行
\n

print("こんにちは。\nお元気ですか？\nそれではまた。")

# 三連引用符(文字列の中で改行したい時に使用)
"""こんにちは。
今日のミーティングですが予定通りの時間に行います。
何か変更があれば連絡してください。"""

# 文字列の繰り返し
"文字列" * 回数

# 数値⇨文字列
str(数値)

# 文字列の長さを取得
len(文字列)

# 文字列の指定したインデックスを取得
文字列[インデックス]

H  E  L  L  O
---------------
 0  1  2  3  4 
-5 -4 -3 -2 -1

# スライス機能
文字列[開始インデックス:終了インデックス]
文字列[:終了インデックス] ⇨ 0から
文字列[開始インデックス:] ⇨ 末尾まで

# formatメソッドを使った文字列の書式設定(python2.6以上)
"xxxx {インデックス:書式指定子} xxxx".format(値)

# 置換フィールドに数値を指定
"名前{0}です。{1}歳。住所は{2}です。".format("Yamada", 18, "Tokyo")

# 置換フィールドに文字列を指定
"名前{myname}です。{myold}歳です。".format(myname="Yamada", myold=18)

書式指定子の指定方法は以下参照
https://www.javadrive.jp/python/string/index24.html

# fメソッドを使った文字列の書式設定(python3.6以上)
f"xxxx {値:書式指定子} xxxx"

```

# 文字列で提供されているメソッド

``` 
#　イテラブルオブジェクト(リストやタプルなど繰り返し可能なオブジェクト)の複数の文字列を指定した区切り文字で連結

区切り文字.join(イテラブルオブジェクト)
print(",".join(("Blue", "Red", "Green")))
>> Blue,Red,Green

# 大文字⇨小文字 
str.lower()

# 小文字⇨文字 
str.upper()

# 先頭大文字、他は小文字
str.capitalize()

# 先頭大文字、他は小文字
str.capitalize()

# 単語毎に最初の文字を大文字、他は小文字
str.title()

# 大文字⇨小文字/小文字⇨大文字
str.swapcase()

# すべての文字列が小文字か判定(真偽値を返す)
str.islower()

# すべての文字列が大文字か判定(真偽値を返す)
str.isupper()

# 文字列に含まれる単語毎に最初の文字が大文字で他は小文字かどうかを判定
str.istitle()

```



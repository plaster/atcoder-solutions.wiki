# Schemeでプロコン

## 入出力

- 「決まった数が最初に与えられて、その回数だけ読む」というパターンがとても多いです。
  - なので、数を指定してリストにまとめる部品があると便利。
  - 拙作テンプレートでは `replist` とか `replist$` とかが該当。
- 行単位で区切りになってるパターンも多いです。
  - 空白の食べ残しを防ぐために `read-line` を使って、その結果を `read` なりするとよいです。
  - `(with-input-from-string (read-line) read)` みたいにします。
  - 拙作テンプレートでは `line-read` とか `line-read$` とかが該当。
- 組み合わせると、二次元データも楽々組み立てられます。
  - 拙作テンプレートでは `read-matrix` が該当。

## 行列操作

二次元データを回転等の操作するお決まりパターン。

### 上下反転

- `(reverse mat)`

### 左右反転

- `(map reverse mat)`

### 転置

- `(apply map list mat)`

### 90度回転

転置と反転でいい。 `reverse-map` とかあったらぴったりなんだけど。。。

- `($ reverse $ apply map list mat)`

### 1行ずつスクロール

- `(pair-for-each (^ (mat) ...) mat)`

### 1列ずつスクロール

- `(apply pair-for-each (^ mat ...) mat)`

## シーケンス一般

インデックスアクセスは書きづらい。リストでうまくやるコツ

### 隣の要素がほしい

- `(for-each (^ (e1 e2) ...) ls (cdr ls))`
- `(for-each (^ (e1 e2 e3) ...) ls (cdr ls) (cddr ls))`
- ほしいだけ並べられるけど、リストが短すぎると `for-each` 以前にエラーなので注意。
- もちろん `map` でもいい。

### ツリーのtraverse

`fold` が使えるはず。

```
(define (traverse seed tree)
  (cond ;; もしくは match tree とかになるかもね
    [ <終了条件をまずは判定する> <終了するときの戻り値> ]
    [ <子ノードのリストを取り出して束縛>
      (fold traverse seed children)
      ]
      ))
```
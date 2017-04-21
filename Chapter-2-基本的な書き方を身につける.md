- [課題](https://github.fork.co.jp/wi/beginning-js/issues/3)
- [みんなの解答](https://github.fork.co.jp/wi/beginning-js/issues/4)

## 課題1 インクリメント演算子

[インクリメント演算子](https://github.fork.co.jp/wi/beginning-js/issues/3#issue-3212)
- `++` をオペランドの前に書いた場合と、後に書いた場合との違いを理解する
- 後に書いた方が良い、前に書くべき等の決まりはない。状況によって使い分ける
- [例えばこんな書き方](https://jsfiddle.net/megurock/tnqq5aLs/)をしている場合は、`++` は前に書かないとダメ。


## 課題2 基本型（プリミティブ）と参照型

[基本型（プリミティブ）と参照型](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-2307)
- 基本型（プリミティブ）は値がコピーされ、参照型は値はコピーされない
- メモリをイメージできるようにする

## 課題3 キャスト（型変換）の罠

[キャスト（型変換）の罠](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3883)
- JavaScriptは緩い言語。できるだけエラーにならないように（余計な）親切をしてくれる
- 残念ながら、JSの親切は厳密性を良しとするプログラミングでは歓迎されず、むしろバグの原因になりかねない。
- `if` 節により暗示的な型変換が行われる
- Number型の `0`、`undefined` は、ともに `false` 判定されるというのがポイント
- どのような値が渡されるかを想定し、適切な条件分岐が行われるようにする
- `typeof` 演算子は、必ずしも確実に型判定を行えるものではないことを理解する


## 課題4 配列のコピー

[配列のコピー](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3884)

- `Array.concat()`、または `Array.slice()` を使う
- ただし、上記の方法では参照型の要素はコピーされない。
- 参照型の内部要素も再帰的にコピーしたい場合は、[lodash](https://lodash.com/)等のライブラリを[使う](https://jsfiddle.net/megurock/72q21zr8/)。
- Objectのディープコピーには、[JQuery.extend](https://api.jquery.com/jquery.extend/) も[便利です](https://jsfiddle.net/megurock/pxhjy58h/)。


## 課題5 || 演算子の活用例
[|| 演算子の活用例](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3885)

- `||` 演算子は、デフォルトパラメータの設定に便利に使える
- `falsy` なパラメータが渡されることがある場合には、`||` ではなく パラメータが `undefined` かどうかで判別する
- （出題の本筋ではありませんが）関数内でパラメータの値を変更するのは好ましくないとされています。一度別の変数に格納してから変更するようにしましょう。

## 課題6 等価演算子(==)と同値演算子(===)
[等価演算子(==)と同値演算子(===)](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3893)

- `==` はJSの「小さな親切」により、暗示的な型変換が行われる
- JavaScriptでは常に `==` は使わずに、`===` による厳密な比較を行うこと

## 課題7 if 文でありがちなBadプラクティス
[if 文でありがちなBadプラクティス](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3894)

- 長いif節は理解しにくい。意味を把握しやすい変数に格納してあげる
- Boolean型の値を持つ変数や関数の名前は `is`、`has`、`can`、`should` などの接頭辞を付けると可読性が高まる

## 課題8 for文でありがちなBadプラクティス
[for文でありがちなBadプラクティス](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3896)

- 一見適切に動作しているような繰り返し文であっても、無駄なループが走っている場合があるので注意する
- `break` や `continue` を適切に使うこと

## 課題9 破壊的/非破壊的なメソッド
[破壊的/非破壊的なメソッド](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3897)

- 参照を操作するメソッドには、元の値を変更するもの（破壊的メソッド）と、しないもの（非破壊的メソッド）がある
- 一般的には非破壊的なメソッドの方がよいとされる（がケースによる）
- 参照型の値を受け取る（または渡す）関数を作成する場合は、コピーを返す（または渡す）べきかどうかを考えること

## 課題10 for文の最適化
[for文の最適化](https://github.fork.co.jp/wi/beginning-js/issues/3#issuecomment-3898)

- ループを回す回数（配列のlengthなど）は、最初に算出しておくこと
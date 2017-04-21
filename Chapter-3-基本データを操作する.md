**後で修正します！（とりあえず僕用のノートコピペ）**

[課題](https://github.fork.co.jp/wi/beginning-js/issues/5)  
[みんなの解答](https://github.fork.co.jp/wi/beginning-js/issues/7)

#  配列と連想配列（ハッシュ）

## Point

| |lengthの取得|名前によるアクセス|列挙順の信頼性|
|:--|:--:|:--:|:--:|
|配列|〇|△(*1)|〇|
|連想配列|△(*2)|〇|×(*3)|


- *1: [Array型にプロパティを追加する荒技](https://jsfiddle.net/megurock/4tnqvjg7/)

- *2: [Object.keys().length](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Object/keys)

- *3: `for in` におけるプロパティの列挙順はJSの仕様に含まれていません
（ブラウザやバージョンによって異なる）

## Try Again :-1: 
 [高田くん](https://jsfiddle.net/takada_yoshiki/xo2a23x1/)、[良枝さん](http://jsfiddle.net/yoshie_s/bncnx2ht/)、[吉原くん](https://jsfiddle.net/yshrkn/d6cefred/2/)

- `getVegetables` は `for in` で走査する必要はないです。

- ブラケット構文（メンバー演算子`[]`）で要素にアクセスします。


# new演算子 or リテラル

## Point

- リテラルで生成できるオブジェクトは、基本的にはnew演算子は使わない

- new演算子によるインスタンス化を行うと、`typeof` 演算子で評価した場合に、`object` 判定されるなど予期せぬ動作をする

- 正規表現の場合は、new演算子を用いた場合にのみ可能なことがあります

# ラッパーオブジェクト

## Point

- プリミティブ値がオブジェクトの振舞いをした際に、内部的に自動的に変換されるオブジェクト

- JavaScriptを書く上では意識しないでもよいが、仕組みは覚えておこう

- プリミティブな整数に対する `toString();` がエラーになるのはなぜだろうね？ :sweat: 

	```js
	// 小数はOK
	3.14.toFiexd(1); // 3.1;
	3.14.toString(); // "3.14"

	// 整数だとNG
	314.toString(); // error

	// 変数に入れてあげるとOK
	var num = 314;
	num.toString(); // "314"

	// StringやBooleanもイケる
	"abc".length; // 5
	true.toString(); // "true"
	```

# 基数変換

## Point

- `(Number.)parseInt`、`Number.toString()` メソッドを使う

- [ビット演算子を使う](https://jsfiddle.net/megurock/3c4wrfz7/) ことも可能


## Good :+1: 

[高田くん](https://jsfiddle.net/takada_yoshiki/58L75jgk/)

# 四捨五入

## Point

- 小数点のn桁の四捨五入は、`Number.toFixed()` や `Number.toPrecision()` を利用可能

- 整数のn桁の四捨五入は、桁数をずらして四捨五入してから戻す。（[例](https://jsfiddle.net/megurock/kdxzxt1y/)）

- マイナスの値の四捨五入には[気を付けよう](https://jsfiddle.net/megurock/05ysear7/)


## Try Again :-1: 

[良枝さん](http://jsfiddle.net/yoshie_s/j1zqfL1w/)

### いま

```js
Math.round(Math.floor(Math.PI * 10000) / 10) / 1000;
```

1. 3.1415926535... (x10000)
1. 31415.926535... (Math.floor)
1. 31415 (/ 10)
1. 3141.5 (Math.round)
1. 3142 (/1000)
1. 3.142

### 改善案

```js
Math.round(Math.PI * 1000) / 1000;
```

1. 3.1415926535... (x1000)
1. 3141.5926535.. (Math.round)
1. 3142 (/1000)
1. 3.142



# 最大値の取得

## Point

- `Math.max()` を使いたいところだが、引数が可変長パラメータの形式になっているので、配列を渡せない..

- ここまでの知識でやるならば、`Array.sort()` で降順（昇順）ソートをして、一番最初（最後）の要素を取得することで可能。

- `Fucntion.apply` が便利ですよ。（なぜ正解率が高い！？ :hushed:  ）

- ES2015(ES6) では、可変長引数に配列を渡す構文が実装されています。  
`myFunc(...[1,2,3]);` 


# 配列のソート

## Point

- `Array.sort()` は文字列で要素を文字列でソートします。（＝あまり使えない :sweat: ）

- 単純な数字も文字列としてソートされるので注意！

  ```js
  [-5, -14, 3, 2].sort();   // [-14, -5, 2, 3] ここでは（たまたま）正常に動いているが..
  [-50, -14, 3, 20].sort();  // [-14, -50, 20, 3]　ダメ！
   ```

- ソート関数を書きます。

- 出題していませんが、ArrayのメソッドにはIE9以上でないと使えないメソッドが多くあります。  
`lodash` を使いましょう。
ie) `Array.forEach`、`Array.filter`、`Array.some`、`Array.map` など

## Good :+1: 

[高田くん](https://jsfiddle.net/takada_yoshiki/1suma7ch/)

# 数値⇔文字列のキャスト

## Point
- `String(myNumber)`、`myNumber.toString()`、`Number(myString)` などが直観的で良いんじゃないかと。

- `+`、`-` 演算子を使ったキャストは高速とのこと（可読性は悪い）

	```js
	// 数値から文字列にキャスト
	var myNumber = 18;
	var str = myNumber + '';
	console.log(typeof str);

	// 文字列から数値にキャスト
	var myString = "13";
	var num = myString - 0;
	console.log(typeof num);
	```

# 文字列の操作

- イロイロある。全部覚えなくても良いが、どういうことができるかは覚えておく

- 正規表現は上級魔法。習得するのは難易度が高いが強力なので、少しずつでも慣れていきましょう

- URLクエリのパースは、キーだけ渡された場合も考慮にいれておくと[良いかな](https://jsfiddle.net/megurock/2ffrjjzj/)。


# NaN

- 0で割るのはやめましょう。

	```js
	console.log(0 / 0); // NaN
	console.log(1 / 0); //Infinity
	```

- `typeof NaN` は `number` 評価されるので注意



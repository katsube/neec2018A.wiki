## 目次
1. [バージョンと歴史](#バージョンと歴史)
1. [実行環境を用意](#実行環境を用意)
    1. [Nodejsのインストール](#nodejsのインストール)
    1. [Nodejsの実行方法](#nodejsの実行方法)
1. [ES2015で追加された仕様](#es2015で追加された仕様)
    1. [let](#let)
    1. [const](#const)
    1. [アロー関数](#アロー関数)
    1. [引数のデフォルト値](#引数のデフォルト値)
    1. [テンプレート文字列](#テンプレート文字列)
    1. [クラス](#クラス)
    1. [その他](#その他)
1. [ブラウザの対応状況](#ブラウザの対応状況)

## バージョンと歴史

|   版  |   公開日   |      特徴      |
| :---: | --------  | ------------- |
|   1   | 1997年06月 | 初版       |
|   2   | 1998年06月 | ISO/IEC 16262 international standardに完全な対応 |
|   3   | 1999年12月 | ・正規表現  ・文字列の改善  ・新しいコントロール構文  ・try/catch  ・数字のその他の書式化フォーマット　 |
|   4   |    放棄    |  |
|   5   | 2009年12月 | ・"strictモード"  ・初期化時に発生しがちなエラー回避。  ・多くの曖昧な部分、および仕様に準拠  ・getterやsetter、JSONライブラリのサポート  ・より完全なオブジェクトの属性のリフレクション |
|  5.1  | 2011年06月 | |
|   6(2015)   | 2015年06月 | 劇的な進化。クラス、モジュール、イテレータ、for/ofループ、Pythonスタイルのジェネレータ、アロー関数、2進数および8進数の整数リテラル、Map、Set、WeakMap、WeakSet、プロキシ、テンプレート文字列、let、const、型付き配列、デフォルト引数、Symbol、Promise、分割代入、可変長引数 |
| 2016  | 2016年06月 | |
| 2017  | 2017年06月 | |

※[Wikipedia](https://ja.wikipedia.org/wiki/ECMAScript)より抜粋


## 実行環境を用意
最近のモダンなブラウザでも実行できますが、ここではNode.jsで実行することにします。

### Nodejsのインストール
1. [Node.jsの公式サイト](https://nodejs.org/ja/)からLTS版をダウンロードしインストールしてください。
    * LTSはLongTermSupportの略称
1. ダウンロードしたmsiファイルをダブルクリックし、画面の指示に従う（基本的にデフォルトのままでOK）
1. PowerShellから `node --version` と叩き、結果が返ってくれば成功

```bash
PS C:\Users\katsube> node --version
v8.11.1
```

### Nodejsの実行方法
`node`に続いてファイルのパスを記述しエンターで実行されます。

```bash
PS C:\Users\katsube> node (ファイルのパス)
```


## ES2015で追加された仕様

### let
`let`でスコープを意識したローカル変数を宣言できます。

```javascript
let foo = "Hello";
{
  let foo = "World";
    console.log(foo);
}
console.log(foo);
```

同じコードを`var`に書き換えると、これまでの地獄のような日々を垣間見ることができます。  
![ECMAScript let](image/ecmascript/let_1.png)

今まで `var` と書いていたところはすべて `let` に置き換えるくらいの勢いで使っていきましょう。


### const
`const`は一度代入した内容を変更しようとするとエラーを出すため、定数を入れておくために利用します。

```javascript
const bar = 100;
bar++;  //エラーになる
```

インスタンスを入れた場合、インスタンス内の値が変化するのは問題ありません。別のインスタンスを代入しようとするとエラーになります。

```javascript
class Foo{
  constructor(){
    this.a = 0;
  }

  add(x){
    this.a += x;
    console.log(this.a);
  }
}

const bar = new Foo();
bar.add(10);
bar.add(15);

bar = new Foo();  //ここでエラーになる
```

インスタンスを格納する変数はすべて `const` を利用するくらいの気持ちで大丈夫です。


### アロー関数
以下の3つの書き方はすべて同じ結果になります。

```javascript
let add1 = function (x, y){
  return(x+y);
}

// functionなどをアロー関数で省略
let add2 = (x, y) => {
  return(x+y);
}

// メソッド(関数)内が1行だけの場合はさらに省略
let add3 = (x, y) => x + y;


console.log( add1(10, 20) );
console.log( add2(10, 20) );
console.log( add3(10, 20) );
```


注意点として、アロー関数は単に省略するだけの物ではなく`this`の動作を変化させます。

```javascript
var Foo = {
    str : 'hello'
  , a1 : function(){
    console.log( this );
  }
  , a2 : () => {
    console.log( this );
  }
};

Foo.a1();  // thisはハッシュFooを指す
Foo.a2();  // thisは実行されたスコープを指す
```

### 引数のデフォルト値
他の言語では当たり前のようにあるこの機能が、正式にJSでも採用されました。

```javascript
function add(x, y=0){
  return(x+y);
}

console.log(  add(10, 20)  );
console.log(  add(10)      );
```

クラス内でも利用可能ですね。

```javascript
class Foo{
  static add( x, y=0 ){
    return(x+y);
  }
}

console.log(  Foo.add(10, 20)  );
console.log(  Foo.add(10)      );
```


### テンプレート文字列
これまで演算子(+)でがんばって結合していましたが、その必要がなくなりました。シングルコーテーションではなく、バッククォートな点に注意。

```javascript
var str = 'Hello';
var hw  = `${str}World`;

console.log(hw);
```


### クラス
ついにJavaScriptでもclass構文によってクラスの定義ができるようになりました。

```javascript
class Foo{
  constructor(){
    this.str = "";
  }

  set(str){
    this.str = str;
  }
  get(){
    return(this.str);
  }
}

var foo = new Foo();
foo.set("HelloWorld");
console.log( foo.get() );
```

ポイントは以下

* コンストラクタは`constructor`メソッドで定義
* プロパティを事前に宣言しておくことはできません
    * `constructor`内で初期化する
* 現状メソッドやプロパティでpublic/private的な機能は用意されていません
    * 通常`public`扱いになります
    * `private`扱いにしたい場合は、`let`などでスコープを区切る、`WeakMap`を使用するなど工夫が必要


#### setterとgetter
`get`,`set`構文を使ってgetterとsetterを定義することもできます。

```javascript
class Foo{
  constructor(){
    this._a = 1;
  }
  set a(val){
    this._a = val;
  }
  get a(){
    return( this._a );
  }
}

var foo = new Foo();
foo.a = 100;
console.log( foo.a );
```

この構文自体はES2015以前にあり、当時は以下のようにハッシュ内での利用がされていました。この方法は自体は現在も利用できます。

```javascript
var Foo = {
    '_a': 1
  , set a (val){ this._a = val }
  , get a (){ return(this._a); }
};

Foo.a = 100;
console.log(Foo.a);
```

#### static
メソッド名の前に `static` をつけると、インスタンスを生成することなくメソッドの実行が可能になります。

```javascript
class Foo{
  static add(x, y){
    return(x+y);
  }
}

console.log(Foo.add(30, 20));
```


#### 継承
`extends`で継承することができます。

```javascript
class Foo{
  constructor(){
    this.str = "";
  }

  set(str){
    this.str = str;
  }
  get(){
    return(this.str);
  }
}

class Fooooooo extends Foo{
  get(){
    return(this.str + 'oooooooooo!');
  }
  //継承元(スーパークラス)のメソッドを呼び出したい場合は
  //メソッド名の前にsuperをつけます。 
  //例： super.set("foo");
}

var foo = new Fooooooo();
foo.set("Foo");
console.log( foo.get() );
```

### その他

#### 可変長引数
```javascript
function foo(x, ...y) {
    console.log(x, y);
}

foo(10, 20, 30);
```

#### 分割代入
```javascript
// 旧
let name = 'Katsube';
let sex  = 'male';
console.log(name, sex);

// 新
let [name, sex] = ['Katsube', 'male'];
console.log(name, sex);
```

#### 配列展開
```javascript
let arr = [2, 3];
function foo(x, y, z){
    console.log(x+y+z);
}

foo(1, 2, 3);
foo(1, ...arr);
```


## ブラウザの対応状況

[Can I Use](https://caniuse.com/)で確認できます。
モダンなブラウザでの対応はずいぶん進みました。



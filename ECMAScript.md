## 目次
1. [ES2015で追加された仕様](#es2015で追加された仕様)

## ES2015で追加された仕様
* `let`と`const`
* `class`
    * `new`
    * `constructor`
    * `static`
    * `extends`
* アロー関数(`=>`)
* 引数のデフォルト値
* 可変長引数
* テンプレート文字列
* その他

### letとconst
letでスコープを意識したローカル変数を宣言できます。
```javascript
let foo = "Hello";
{
  let foo = "World";
  console.log(foo);
}
console.log(foo);
```

# 作業記録
## 2021/01/11
「自作エミュレータで学ぶx86アーキテクチャ　コンピュータが動く仕組みを徹底理解！」を読んでx86エミュレータを実装する。
書籍ではC言語で実装されていたが、勉強のためにRustを使って実装してみる。

書籍の「2.3章 初めてのエミュレータ」から実装を始める。まずファイルの読み込み部分。
次のRustチュートリアルが参考になりそう。

* 入出力プロジェクト-コマンドラインプログラムを構築する
https://doc.rust-jp.rs/book-ja/ch12-00-an-io-project.html

**早速Rustの洗礼を受ける。**
次のプログラムがコンパイルエラーとなった。
このプログラムは`env::args().collect()`でコマンドライン引数を`Vec`型の値として取得して、
その1番目の要素を変数`filename`に代入してから表示しようとしたもの。

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    let filename = args[1];

    println!("filename = {}", filename);
}
```

エラーメッセージは下記の通り。
変数`filename`への代入で怒られている。

```
$ cargo run hoge
   Compiling x86_emu v0.1.0 (/workspaces/rust_prj/x86_emu)
error[E0507]: cannot move out of index of `Vec<String>`
 --> src/main.rs:5:20
  |
5 |     let filename = args[1];
  |                    ^^^^^^^
  |                    |
  |                    move occurs because value has type `String`, which does not implement the `Copy` trait
  |                    help: consider borrowing here: `&args[1]`

error: aborting due to previous error

For more information about this error, try `rustc --explain E0507`.
error: could not compile `x86_emu`

To learn more, run the command again with --verbose.
```

このエラーはRustの所有権という仕組みによるもの。
Rustチュートリアルでは下記で解説されている。

* 所有権を理解する
https://doc.rust-jp.rs/book-ja/ch04-00-understanding-ownership.html

簡単な例として次のプログラムを見てみる。
このプログラムもコンパイルエラーとなる。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    
    println!("{}, world!", s1);
}
```

mainの1行目の`String::from("hello")`はメモリのヒープ領域に`String`型の値`"hello"`を生成して、
変数`s1`にはヒープ領域にある`"hello"`へのポインタが代入される。

通常、ヒープ領域に確保されたメモリは使われなくなったら手動(free)かGCによって解放される必要がある。
Rustでは手動でもGCでもなく、メモリを指す変数がスコープを抜けたとき自動で解放する仕組みを採用している。

しかし、この「変数がスコープを抜けたとき、変数が指すメモリを解放する」という規則に従うと、
上のプログラムのように`let s2 = s1;`として変数`s1`と`s2`が同じメモリを指している場合、
mainのスコープを抜けたときに変数`s1`と`s2`が同じメモリを二重に解放してしまうことになってしまう。

そのため、Rustでは`let s2 = s1;`とした時点で変数`s1`は無効にしてしまう。
これを変数`s1`の所有権が変数`s2`に移動するという。
所有権が移動した変数にアクセスしようとする(この場合は`println!("{}, world!", s1);`の部分)と次のようにコンパイルエラーとなる。

```
error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:5:28
  |
2 |     let s1 = String::from("hello");
  |         -- move occurs because `s1` has type `String`, which does not implement the `Copy` trait
3 |     let s2 = s1;
  |              -- value moved here
4 |     
5 |     println!("{}, world!", s1);
  |                            ^^ value borrowed here after move
```

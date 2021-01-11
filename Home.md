# 作業記録
## 2021/01/11
「自作エミュレータで学ぶx86アーキテクチャ　コンピュータが動く仕組みを徹底理解！」を読んでx86エミュレータを実装する。
書籍ではC言語で実装されていたが、勉強のためにRustを使って実装してみる。

書籍の「2.3章 初めてのエミュレータ」から実装を始める。まずファイルの読み込み部分。
次のRustチュートリアルが参考になりそう。

* 入出力プロジェクト-コマンドラインプログラムを構築する
https://doc.rust-jp.rs/book-ja/ch12-00-an-io-project.html

ここで早速Rustの洗礼を受ける。
次のプログラムがコンパイルエラーとなった。

このプログラムは`env::args().collect()`でコマンドライン引数を`Vec`の値として取得して、その1番目の要素を表示しようとしたもの。

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    let filename = args[1];

    println!("filename = {}", filename);
}
```

エラーメッセージは下記の通り。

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
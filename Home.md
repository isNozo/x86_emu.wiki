# 作業記録
## 2021/01/15
ファイルの読み込みを実装する。
標準ライブラリの`std::io::Read`のドキュメント例題を参考にする。

https://doc.rust-lang.org/std/io/trait.Read.html#method.read_to_end

特に問題なさそう。

```rust
    // open file
    let mut file = File::open(filename)
        .expect("file not found");

    // read file as byte
    let mut memory: Vec<u8> = Vec::new();
    file.read_to_end(&mut memory)
        .expect("something went wrong reading the file");

    println!("Contents:\n {:02x?}", &memory);
```

適当なテキストファイルのバイナリを取得することができている。

```
$ hexdump README.md | head -n 3
0000000 2023 3878 5f36 6d65 0a75 80e3 e58c 8586
0000010 94e7 e5b0 ac85 a4e5 e3aa 8180 b8e4 e58a
0000020 9db7 a4e5 e4a7 8bbb bcef e88c aa87 bde4
$ cargo run README.md
    Finished dev [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/x86_emu README.md`
Contents:
 [23, 20, 78, 38, 36, 5f, 65, 6d, 75, 0a, e3, 80, 8c, e5, 86, 85, e7, 94, b0, e5, 85, ac, e5, a4,
...
```

ちなみに`File::open`したファイルは、スコープを抜けると解放してくれるらしい。
メモリ資源の管理を言語仕様で保証してくれているのがRustらしい部分なのかな？

https://doc.rust-lang.org/std/fs/struct.File.html

> Files are automatically closed when they go out of scope. Errors detected on closing are ignored by the implementation of Drop. Use the method sync_all if these errors must be manually handled.

それから完全な脱線だけど、githubのActionsというCI/CD?のような機能が気になっていたのでこれを機に使ってみる。
githubのWebUIからなにも考えずに下記の初期テンプレートのymlファイルでボタンをポチポチと押すだけでビルドが走った。（テストは書いていないので意味なし）

```yml
name: Rust

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

env:
  CARGO_TERM_COLOR: always

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2
    - name: Build
      run: cargo build --verbose
    - name: Run tests
      run: cargo test --verbose
```

githubのCI/CDといえば有名なリポジトリのREADMEにある例の緑色のバッジ。
あるとカッコいいので特に意味もなく付けてみる。

Actionsのページからworkflowを選択して`Create status badge`からバッジのMarkdownが生成される。

![キャプチャ](https://user-images.githubusercontent.com/33536862/104727941-850fda00-5779-11eb-951a-ec076c543998.PNG)

生成されたMarkdown。

```
![Rust](https://github.com/isNozo/x86_emu/workflows/Rust/badge.svg)
```

これをREADME.mdに適当に張り付ける。

![キャプチャ](https://user-images.githubusercontent.com/33536862/104728788-c81e7d00-577a-11eb-92ce-838b614ca5f9.PNG)

**とてもカッコいい。**
これがあるだけで、まるでちゃんとメンテされたリポジトリに見える。

## 2021/01/13
先日の話の続き。

所有権が移動した変数はアクセスができなくなってしまう。
これだとまだその変数を使いたいとき不便なので、所有権を移動せずに参照だけ渡すことができる。
下記のように`&`をつけると参照を渡すことができる（参照を渡すことを借用という？）。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = &s1;
    
    println!("{}, world!", s1);
}
```

`let s2 = &s1`の部分は`s1`の参照を`s2`に渡しているだけなので、`s1`が指すメモリの所有権はまだ`s1`が持っている。
そのため、`println!("{}, world!", s1);`の部分で`s1`にアクセスすることができている。

話を元に戻すと、下記のプログラムも同じようなエラーのように見える。
`args[1]`はコマンドライン引数から受け取った文字列への所有権を持っている。
その所有権を`let filename = args[1];`で移動しているところでコンパイルエラーとなっている。

※ ここで疑問に思ったのは、所有権が移動した後にargs[1]にアクセスしているわけでもないのにコンパイルエラーとなっているのが変だと思った。
`Vec`型の値の中で歯抜けに所有権が移動しているような構造は許されていないからとか？

```rust
    let args: Vec<String> = env::args().collect();
    let filename = args[1];
```

このエラーへの対処は、エラーメッセージにも書かれているように参照を渡してあげれば解決。めでたし。

```rust
    let args: Vec<String> = env::args().collect();
    let filename = &args[1];

    println!("filename = {}", filename);
```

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

対処方法は後日。
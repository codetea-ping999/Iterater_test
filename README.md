# Iterater_test

An early Java study of the Iterator pattern. The three source files show how a collection can provide a cursor without specifying how it stores its elements.

Java の Iterator パターンを学んだ初期の記録です。要素の格納方法を決めずに、集合から走査用のオブジェクトを受け取るための宣言を読めます。

![Aggregate.createIterator() returns the local Iterator interface with first, next, isdone and getItem](iterator-flow.svg)

*Source declarations only. The diagram shows a return type, not a call sequence.*

*ソースの宣言をもとにした図です。矢印は戻り値の型を表し、呼び出し順は示していません。*

## Read the source / ソースの読み方

1. [Aggregate.java](Aggregate.java) — Start with the return type of `createIterator()`. まず戻り値の型 `Iterator` を確認します。
2. [Iterator.java](Iterator.java) — This project defines its own interface. Notice the lowercase `isdone()` and the `Object` return type of `getItem()`. ここで使うのは独自のインターフェースです。標準の `java.util.Iterator` とはメソッド名や戻り値が異なります。
3. [IteratorTest.java](IteratorTest.java) — The class body is empty. クラスの中身は空で、テスト処理もありません。

## Compile the source / ソースのコンパイル

Use a JDK with `javac`. From the repository root, create a fresh output directory and use it as the only classpath entry. This keeps the existing binaries out of the check.

JDK の `javac` を使います。リポジトリ直下で空の出力先を新規作成し、そこだけをクラスパスに指定すると、既存のクラスファイルを参照せずに確認できます。

```sh
mkdir iterator-check
javac -proc:none -classpath iterator-check -d iterator-check Aggregate.java Iterator.java IteratorTest.java
```

Expect three new files in `iterator-check/` — `Aggregate.class`, `Iterator.class` and `IteratorTest.class`. 出力先にこの3ファイルが生成されればコンパイルは完了です。

## Limits / 確認できる範囲

The Java sources contain no concrete iterator or `main` method. There is no runnable example to launch from these sources. Traversal order and behavior after the last element remain unspecified. Existing binaries were not executed.

公開されている Java ソースには具体的な実装と `main` メソッドがないため、この3ファイルから起動できるサンプルはありません。走査順や末尾を過ぎたときの挙動は未定義です。既存のバイナリは実行していません。

# AllenNLPの基本的な使い方
## 学習
名前がついてるmodel, taskなら1はいらない
1. (dataset_reader, modelを書く)
2. configを書く
3. `allennlp train`につっこむ

* `-f`: outputを上書き

## 評価
学習でできたarchive fileを`allennlp evaluate`に突っ込むだけ

## 推論
学習でできたarchive fileを`allennlp predict`に突っ込むだけ

## serve
学習でできたarchive fileを`allennlp serve`に突っ込むだけ

## 日本語対応
* 概ね日本語でもそのまま動く
* tokenizerは自作する必要あり（mecabはこのrepositoryのsrcにある）
* transformerベースのindexerは一部エラー吐く（この場合は、srcの`japanese_*`を代わりに使えばエラーなくなる）

## configのテンプレート
- [config template](https://github.com/ujiuji1259/allennlp_src/wiki/config-template)

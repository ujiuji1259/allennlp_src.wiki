# dataset readerのconfigテンプレ

## 基本
`type`と`token_indexers`、`tokenizer`を指定

## type
色々あるので、各自使いたいやつを使う
* `conll2003` (for NER)
* `iob_reader` (for NER　自作)
* `text_classification_json` (for classification `{"text": 本文, "label": ラベル}`のjsonl形式で入力)

## token_indexers  
token -> token_idのやり方を指定できる  
複数indexerを指定できて、後でそれぞれのindexerから変換されたembeddingをconcatできる  
transformerの`model_name`はpathでもいける

* word-level indexers  
大体これでいい（vocabが無い場合、学習データからtoken->token_idのmappingを勝手に作ってくれる）
```
"type": "single_id",
"lowercase_tokens": false
```

* character-level indexers
```
"type": "characters"
```

* ELMo  
character-levelなので、word levelは追加でindexerを入れる
```
"type": "elmo_characters"
```

* transformer (for classification)   
classification用（indexerに渡す時点でsubwordまで分割されてる時）
```
"type": "pretrained_transformer",
"model_name": "bert-base-uncased"
```  

* transformer (for tagger)   
NER用（word単位でindexerに渡して、indexerのなかでsubwordに分割）
```
"type": "pretrained_transformer_mismatched",
"model_name": "bert-base-uncased"
```

* transformer (日本語モデルでエラー出る時)  
special tokenの確認？でdummy tokenを入れるとき`a`とか`b`とかがvocabにないとエラー吐くので  
その時用   
```
"type": "japanese_pretrained_transformer_mismatched",
"model_name": "bert-base-uncased"
```

## NER
`iob_reader`は自作なのでsrcをincludeしてください（`allennlp train --include-package src`）
```
{
    "dataset_reader": {
        "type": "iob_reader",
        "token_indexers": {
            "tokens": {
                "type": "single_id",
                "lowercase_tokens": false
            }
        }
    }
}
```

## classification
`mecab`は自作なのでsrcをincludeしてください（`allennlp train --include-package src`）
```
{
    "dataset_reader": {
        "type": "text_classification_json",
        "tokenizer": {
            "type": "mecab",
            "dic_path": "/opt/mecab/lib/mecab/dic/mecab-ipadic-neologd",
            "user_dic_path": "/opt/mecab/lib/mecab/dic/MANBYO_201907_Dic-utf8.dic"
        },
        "token_indexers": {
            "tokens": {
                "type": "single_id",
                "lowercase_tokens": false
            }
        },
        "max_sequence_length": 400
    }
}
```
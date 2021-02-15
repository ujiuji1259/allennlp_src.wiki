# dataset readerのconfigテンプレ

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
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
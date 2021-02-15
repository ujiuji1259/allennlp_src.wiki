# modelのconfigテンプレ

## 基本  
用意されてるmoduleを組み合わせて使う（もしくは自作したmoduleを`register`して指定する）  
用意されてるmoduleとしては
* TokenEmbedders
* Seq2SecEncoders
* Seq2VecEncoders  
などなど

各々の引数は、各関数の引数と一致しているので、（分からない|他の機能を知りたい）場合は[code](https://github.com/allenai/allennlp)を確認  

## modules
### TokenEmbedders  
* simple embedding  
pretrained fileは各行が`token v1 v2....`の空白くぎりのtxtファイル  
他にもnorm関係のoptionがある
```
"type": "embedding",
"embedding_dim": 100, //embeddingの次元, required
//ここからはoptional
"projection_dim": 2, //embeddingをこの次元のベクトルに変換（基本いらなそう）
"trainable": true, //defaultはtrue
"pretrained_file": "/path/to/embedding.txt.gz" //gzでもtxtでもどっちでもいい
```

* character embedding  
`embedding`にcharacter->vectorの`Token embedder`を、  
`encoder`にcharacterのvectors -> token vectorのエンコーダを使う（大体CNNな気がする）
```
"type": "character_encoding",
"embedding": {
    "type": "embedding",
    "embedding_dim": 4
},
"encoder": {
    "type": "cnn",
    "embedding_dim": 4,
    "num_filters": 10,
    "ngram_filter_sizes": [3],
}
```

* ELMo  
```
"type": "elmo_token_embedder",
"options_file": "/path/to/optionfile",
"weight_file": "/path/to/weightfile",
"requires_grad": true //defaultはfalse
```

* transformer  
```
"type": "pretrained_transformer",
"model_name": "bert-base-uncased" //localのpathでもok
```
# modelのconfigテンプレ

## 基本  
`module`の組み合わせからなる`model`を指定する  
用意されてる`model`は
* `basic_classifier`  
* `simple_tagger`  
* `crf_tagger` (allennlp models)  
などなど

用意されてるmoduleを組み合わせて使う（もしくは自作したmoduleを`register`して指定する）  
用意されてるmoduleとしては
* TokenEmbedders
* Seq2SecEncoders
* Seq2VecEncoders  
* Initializer
* Regularizer
などなど

各々の引数は、各関数の引数と一致しているので、（分からない|他の機能を知りたい）場合は[code](https://github.com/allenai/allennlp)を確認  

## model
### text classifier  
1. `text_field_embedder`でembedding
2. `seq2seq_encoder`でlstmなどをかます
3. `seq2vec_encoder`で固定長ベクトルに
4. (feedforwardかます)
でオッケー。最後のoutput層は何も指定しなくてもdefaultでついてる
```
"type": "basic_classifier",
"text_field_embedder": {
    "token_embedders": {
        "tokens": {
            TokenEmbedder
        }
    }
},
"seq2seq_encoder": {
    Seq2SeqEmbedder
},
"seq2vec_encoder": {
    Seq2SeqEmbedder
},
"feedforward": { //optional
"input_dim": 16,
    "num_layers": 1,
    "hidden_dims": 20,
    "activations": "relu",
    "dropout": 0.1
},
"dropout": 0.0, //optional
"initializer": //optional
```

### simple NER 
単純な線形層によるtagger  
1. `text_field_embedder`でembedding
2. `encoder`でlstmなどをかます
でオッケー。最後のoutput層は何も指定しなくてもdefaultでついてる
```
"type": "simple_tagger",
"text_field_embedder": {
    "token_embedders": {
        "tokens": {
            TokenEmbedder
        }
    }
},
"encoder": {
    Seq2SeqEmbedder
},
"calculate_span_f1": true, //defaultはfalse。entity単位のf1 score計算してくれる。label encodingが必要
"label_encoding": "BIO", //"BIO", "IOB1"などから選べる
"verbose_metrics": true, //各ラベルのスコアを出してくれる
"initializer": //optional
```

### CRF  
`simple tagger`とほぼ同じconfigで、CRFつけてくれる  
[allennlp models](https://github.com/allenai/allennlp-models)のインストールが必要
```
"type": "crf_tagger",
"include_start_end_transitions": false,
"constrain_crf_decoding": true,
```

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

### Seq2SeqEncoder
seqence of vectors -> sequence of vectorsのencoder  
lstmとかpytorchにあるやつは大体wrapされているので調べると大体ある

* gru, lstmなど  
```
"type": "gru", //"lstm"でも
"input_size": 200, //embeddingにあわす
"hidden_size": 100,
//こっからoptional
"num_layers": 1, //1
"dropout": 0.0, //0.0
"bidirectional": true, //false
```

* 恒等写像  
何もしない  
主にtransformerを使うときに、seq2seqは何もしてほしく無い時に使う
```
"type": "pass_through",
"input_dim": 768
```

## Seq2VecEncoder 
seqence of vectors -> vectorのencoder 
* CNN  
```
"type": "cnn",
"embedding_dim": 4,
"num_filters": 10,
"ngram_filter_sizes": [3],
```

* gru, lstmなど  
```
"type": "gru", //"lstm"でも
"input_size": 200, //embeddingにあわす
"hidden_size": 100,
//こっからoptional
"num_layers": 1, //1
"dropout": 0.0, //0.0
"bidirectional": true, //false
```

* 足すor平均
```
"type": "bag_of_embeddings",
"embedding_dim": 768,
"averaged": false
```

* BERT pooler  
pretrained modelのpoolerを使って[CLS]をとってくる  
[CLS]のあと１層入ってる
```
"type": "bert_pooler",
"pretrained_model": "bert-base-uncased"
```

### Initializer/Regularizer
```
"regexes": {
    ["name_of_parameters", "type"]
}
```
# trainer/data_loaderのconfigテンプレ

## data loader
普通にすればしたのでいい
```
"batch_size": 8,
"shuffle": true
```

sortとかしたい場合は
```
"batch_samplers": {
    "type": "bucket",
    "sorting_keys": List[field name],
    "batch_size": 16
}
```

## trainer
### 基本  
下のパラメータを指定できる
* optimizer
* patience (Number of epochs to be patient before early stopping)
* validation_metric ("+" or "-"/ "accuracy,loss", "+"とかは大小どっちが良い値を示すか)
* num_epochs
* cuda_device (-1 == cpu)
* grad_norm (最大この値になるようにgradientをrescale)
* grad_clipping
* learning_rate_scheduler
* callbacks

### optimizer

```
"type": "adam"
"parameter_groups": [
    [["text_field_embedder*"], {"lr": 5e-5}]
]
```

### learning rate scheduler
```
"type": "linear_with_warmup",
"warmup_steps": 100
```
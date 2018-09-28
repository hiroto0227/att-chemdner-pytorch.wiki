# Note
- batch_size(100)が大きすぎるとlossが全然下がらない。
- 100epoch回した時にか学習が起こった。


# 単純なLSTMでの実験

### 実験条件
- Embed->LSTM->Linear->LogSoftmax
- CostFunction: NLLloss
- Optimizer: SGD
- Batch Size: 10
- Epoch: 50
- embed_dim: 300
- hidden_dim: 1000

### 結果
- かかった時間: 59,971[sec] -> 1,000[min] -> 16.5[hour]
- [結果のグラフ](https://www.dropbox.com/s/9bbzqfjxzbeqbbh/lstm_results_graph.png?dl=0)
- [result png](https://www.dropbox.com/s/9bbzqfjxzbeqbbh/lstm_results_graph.png)

### 備考
- validのデータをtest dataでやってしまっていた。
- 徐々にvalidのF値がよくなっていたのでもう少し続ければもっと上がると思った。


# BiLSTMCRFでの結果
### 実験条件
- Embed->LSTM->Linear->LogSoftmax->CRF
- CostFunction: CRFのLOSSを最大に
- Optimizer: SGD
- Batch Size: 10
- Epoch: 56
- embed_dim: 300
- hidden_dim: 1000

### 結果
- testデータでの結果
- precision: 0.8410895514539622
- recall: 0.6266896524703209
- f1score: 0.7182308037718905

### training経過
- かかった時間: 70,946[sec] -> 1,182[min] -> 19.7[hour]
- 1epochの平均: 1,266[sec] -> 21.1[min]
    - 上の表記はevaluateの時間も入っている。
- [結果のグラフ](https://www.dropbox.com/s/hahbe1v9b5492b2/result_epoch_bilstm_crf_201809261320_10bs.csv?dl=0)
- [result png](https://www.dropbox.com/s/6hn2b8phy9e7xd5/bilstm_result.png?dl=0)

### 備考
- valid_dataでスコアを出した。
- 初めの方はonlyLSTMとは逆で、precisionが高く、recallが低くなった。

# GPU & Pretrain VectorでのBiLSTMCRFでの結果
### 実験条件
- Embed->LSTM->Linear->LogSoftmax->CRF
- CostFunction: CRFのLOSSを最大に
- Optimizer: SGD
- Batch Size: 10
- Epoch: 50
- embed_dim: 300
- hidden_dim: 1000

### 結果
- precision: 0.6983890323284483
- recall: 0.7524585667829017
- f1score: 0.7244162800347026

### training経過
- かかった時間: 500[min] -> 8[hour]
- 1epochの平均: 634[sec] 10[min]
- [結果のグラフ](https://www.dropbox.com/s/7kxykqjz7w8c08u/result_epoch_bilstm_crf_201809271338_10bs.csv?dl=0)

### 備考


# Dropout有りBiLSTMCRFでの結果
### 実験条件
- Embed->LSTM->dropout(0.5)->Linear->LogSoftmax->CRF
- CostFunction: CRFのLOSSを最大に
- Optimizer: SGD
- Batch Size: 10
- Epoch: 100
- embed_dim: 300
- hidden_dim: 1000

### 結果
- precision: 0.8180299601250135
- recall: 0.5947968499000901
- f1score: 0.6887774778249132

### training経過
- かかった時間(100epoch): 1000[min] -> 16.667[hour]
- 1epochの平均: 643[sec] -> 10[min]
- [結果のグラフ](https://www.dropbox.com/s/orzfyyl8erojcrc/result_epoch_bilstm_crf_201809272246_10bs.csv?dl=0)
- [result png](https://www.dropbox.com/s/2v2lqegc8s35lhj/BiLstmCrf_100ep.png?dl=0)

### 備考
- validによるprecisionやrecallやfscoreは30epochほどで頭打ちになっている。
- lossは100epochを超えても下がり続けている・。
- 50epochの時よりもtestでの結果が低いのでか学習している？

# LSTMのLayer数を3にしたBiLSTMCRFでの結果
```
python3.7 train.py --epoch 50 --batch_size 10 --gpu --early_stop --num_layers 3
```

### 実験条件
- Embed->LSTM(num_layers=3)->Linear->LogSoftmax->CRF
- CostFunction: CRFのLOSSを最大に
- Optimizer: SGD
- Batch Size: 10
- Epoch: 50
- embed_dim: 300
- hidden_dim: 1000

### 結果
- precision:
- recall:
- f1score:

### training経過
- かかった時間: 
- 1epochの平均: 562[sec]
- [結果のグラフ]()
- [result png]()

### 備考
- Early Stopも採用した



# Characterの素性も加えてのBiLSTMCRFでの結果
### 実験条件
##### Character
- Char->CharEmbed-> 
- Embed->LSTM->Linear->LogSoftmax->CRF
- CostFunction: CRFのLOSSを最大に
- Optimizer: SGD
- Batch Size: 10
- Epoch: 50
- embed_dim: 300
- hidden_dim: 1000

### 結果
- precision:
- recall:
- f1score:

### training経過
- かかった時間: 
- 1epochの平均: 
- [結果のグラフ]()
- [result png]()

### 備考

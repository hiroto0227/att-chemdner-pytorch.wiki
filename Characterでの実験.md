# Character Level BiLSTMCRF


## model Arch
```python
model: CharLSTMCRFTagger(
  (embed): Embedding(225, 100)
  (lstm): LSTM(100, 25, bidirectional=True)
  (hidden2tag): Linear(in_features=50, out_features=7, bias=True)
  (crf): CRF(num_tags=7)
)
```


## 結果
[csv](https://www.dropbox.com/s/9jodvb9ib9qkdjo/result_epoch_char_bilstm_crf_201810122349_10bs.csv?dl=0)

# MultiSubwordAttention

## 問題
- Memory Errorになってしまう。

## script
commit 724e329eba36d013e7e36e42a7582f90f765849f
https://github.com/hiroto0227/att-chemdner-pytorch/tree/724e329eba36d013e7e36e42a7582f90f765849f
>>> python3.7 train_multi_subword_attention.py --gpu --early_stop --batch_size 2 --epoch 200
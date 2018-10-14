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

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

# Language model

A Jupyter notebook for building a small decoder-only Transformer in PyTorch. The goal is to predict the next token in a story using the tokens that come before it.

## Try the tokenizer

Open the notebook with a Python kernel that has PyTorch installed. Run the first two cells, then try this line with the opening words of [the included stories](english_stories.txt).

```python
tokenize_text("Just before sunset, Jack")
# ['Just', 'before', 'sunset', ',', 'Jack']
```
## Current status

Token splitting, vocabulary creation, and positional encoding are available to try. The tokenizer’s encode/decode methods and the decoder’s forward pass are unfinished. Training and text generation are still ahead.

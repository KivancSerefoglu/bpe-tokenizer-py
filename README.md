# BPE tokenizer from scratch

A minimal Byte Pair Encoding (BPE) tokenizer in plain Python, using only the standard library. It learns merge rules from a text file, then uses them to split unseen text into subwords.

Built for CS 585 (Natural Language Processing) at Illinois Institute of Technology, Fall 2026.

## How it works

- **Cleaning:** every run of non-letter characters becomes a space, and words are split on whitespace. Case is kept.
- **Learning:** each word starts as single letters plus a stop token (`|`). On every step the most frequent adjacent pair is merged into a new token, for `K` merges.
- **Segmenting:** the learned merges are applied to each test word in the order they were learned.

## Usage

Requires Python 3.10 or newer.

```bash
python bpe_tokenizer.py K TRAIN_FILE TEST_FILE
```

For example:

```bash
python bpe_tokenizer.py 300 TRAIN_2000.TXT TEST.TXT
```

Both input files must be in the same folder as the script. If `K` is zero or negative, it falls back to 5.

The script prints the training time, tokenization time and first 20 tokens, and writes two files:

- `vocab.txt`: the vocabulary, with learned tokens in merge order
- `result.txt`: the tokenized test text

## Example

How `another` is split after training on `TRAIN_2000.TXT`:

| Merges | Tokens |
|---|---|
| 0 | `a` `n` `o` `t` `h` `e` `r` `\|` |
| 15 | `a` `n` `o` `the` `r\|` |
| 109 | `a` `no` `ther\|` |

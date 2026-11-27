# GPT From Scratch

**A language model built from the ground up, learning to write one character at a time.**

What actually happens inside GPT? Instead of using a pretrained model or calling an API, I decided to build a decoder-only Transformer myself using PyTorch.

From tokenization and embeddings to causal self-attention and autoregressive generation, every core component was implemented and trained from scratch.

The result is a 2.73-million-parameter language model trained on over 1.15 million characters of text.

## The Architecture

The model follows a GPT-style decoder-only Transformer architecture.

**Core components:**
- Character-level tokenization
- Token and positional embeddings
- Causal self-attention
- Multi-head attention
- Feed-forward neural networks
- Residual connections
- Layer normalization
- Autoregressive text generation

### Model Configuration

| Parameter | Value |
|---|---:|
| Parameters | 2,731,584 |
| Embedding dimension | 128 |
| Attention heads | 4 |
| Transformer layers | 3 |
| Context length | 256 |
| Batch size | 32 |
| Dropout | 0.2 |
| Learning rate | 0.0002 |
| Training iterations | 20,000 |
| Optimizer | AdamW |
| Hardware | CUDA |

## Dataset

The model was trained on approximately 1.15 million characters.

| Dataset split | Size |
|---|---:|
| Training | 1,037,255 |
| Validation | 115,251 |
| Total | 1,152,506 |

The model uses next-character prediction with cross-entropy loss.

Given a sequence of characters, it learns to predict the next character at every position.

## Training Results

Training ran for 20,000 iterations on CUDA.

| Metric | Loss |
|---|---:|
| Initial training loss | 4.5099 |
| Initial validation loss | 4.5105 |
| Best validation loss | 1.1529 |
| Final training loss (step 19,950) | 0.8818 |
| Final validation loss (step 19,950) | 1.1532 |
| Reported final loss | 0.9676 |

### Training Progress

![Training and validation loss](assets/training_curve.png)

The model made substantial progress throughout training. Both losses dropped from approximately 4.51 to around 1.15 for validation.

Towards the end, training loss continued decreasing while validation loss stabilized. This suggests a growing generalization gap, although validation performance remained relatively stable.

## Text Generation

After training, I tested the model using an opening passage from *Crime and Punishment* by Fyodor Dostoevsky.

**Prompt:**

> It was late in the evening when Raskolnikov finally left his room. The streets were almost empty, and a strange feeling had taken hold of him...

**Generated output:**

```text
He uts and he takes out of his

hand.... He stopped in the street.



“And what is it?” he shouted, and he seemed to their rooms. “With his

papers, and it already came here took a lodging-skhoow men are last, so.

And I’ve taken up ten the whole strength trem in and looked for Asas he

will cut that summersting stupid me and stared a man of gesture and

dancible, triumphantly and perhaps, will annoyance to speak point,

too, as though Karl psya, “chintes

or traces, Rodion Romanovitch, I con
```

The output is far from coherent, but it is interesting to see what a relatively small model can learn.

It has begun producing dialogue, punctuation, names, and word-like structures. At the same time, it struggles with spelling, grammar, and maintaining coherent sentences.

This is the result of learning statistical patterns from text rather than understanding language in the human sense.

## What I Learned

This project gave me hands-on experience with the mechanisms behind modern language models:

- How tokenization and vocabulary construction work.
- How embeddings represent tokens and positions.
- How queries, keys, and values interact in self-attention.
- Why causal masking is necessary.
- How multi-head attention operates.
- How Transformer blocks process information.
- How autoregressive text generation works.
- How training and validation loss reveal model behavior.

## Technologies

- Python
- PyTorch
- CUDA
- Google Colab

## What's Next?

This project is a starting point for exploring language models beyond their basic architecture.

Future experiments include alternative tokenization strategies, larger context windows, different model configurations, and improvements to training and text generation.

---

**Built from scratch. Trained from scratch.**
---
title: "Training a Simplified BERT from Scratch"
date: 2026-02-01
author: "Hongtao Hao"
slug: bert
draft: false
toc: true
tags: llm
---

*This post was translated with AI from the [Chinese original](/cn/2026/02/01/bert/).*


BERT's job is to produce context-dependent vector representations. Here is an example in Chinese:

- 「你来就来，还带礼物。你几个意思啊？」 ("You could have just come. Why bring a gift? What do you *mean* by this?")
- 「别多想。我就意思一下」 ("Don't overthink it. It's just a small *token*.")
- 「我看不懂这句话里这个词是什么意思」 ("I don't understand what this word *means* in this sentence.")
- 「你这么说就没意思了啊」 ("If you put it that way, it's no *fun* anymore.")

As you can see, the word 「意思」 (*yìsi*, literally "meaning") means something different in each sentence. So we certainly can't assign one static vector to the same word everywhere.

Context-dependent representation means that even for the same word, we want different vectors in different contexts. How do we achieve that? With the attention mechanism, from the famous paper [Attention is all you need](https://arxiv.org/abs/1706.03762). The Transformer architecture in that paper has both an encoder and a decoder, but BERT only uses the encoder.

Before training, we need a "token-to-vector" lookup table, which I'll call the vocabulary table. We collect all the characters in one place. At the start, we can assign vectors at random. For example, the vector for 「你」 ("you") could be `[0.1, -0.5, 0.9]`. Real training uses many more dimensions, but this is a demonstration, so I'm keeping it simple. Note that at this point, the same token always has the same vector.

The core of BERT training goes like this. Pick a random sentence, such as 「你这么说就没意思了啊」, and mask one character, such as 「说」 ("say"): 「你这么 MASK 就没意思了啊」. We treat MASK as a token in its own right.

1. Each token gets its vector from the lookup table.
2. Add positional representations, which tell the model where each token sits.
3. Pass through multiple layers of self-attention to get a new vector for each token. We'll cover this next.
4. Pass the output vector of the MASK token through a classifier, which gives the probability of each token in the vocabulary being the masked one.

Note that 「意思」 is one word and ideally shouldn't be split, but Chinese word segmentation is hard and error-prone. The power of BERT is that even if the input is the separate characters 「意」 and 「思」, after attention the vector for 「意」 absorbs information from 「思」 and ends up close to the concept of 「意思」.

## Computing Self-Attention by Hand

To really understand how self-attention is calculated, let's set aside the complicated formulas and work through the simplest possible example.

**Setup:**
* The input is just two English words: **one cat**.
* Assume the vector dimension (`$d_{model}$`) is **3**.
* The input vectors (`$X$`) are:
{{< indentedblock >}}
- one: `[1, 0, 2]`
- cat: `[-1, 2, 0]`
{{< /indentedblock >}}
That is:

`$$ X = \begin{bmatrix} 1 & 0 & 2 \\ -1 &2 & 0 \end{bmatrix} $$`

### Step 1: Prepare the Weight Matrices (Q, K, V)

Self-attention needs three weight matrices, `$W^Q, W^K, W^V$`. To make the arithmetic easy, I assume the model has currently learned the weights below. I deliberately chose simple integer matrices for this demonstration:

`$$
W^Q = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \quad
W^K = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}, \quad
W^V = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}
$$`

### Step 2: Compute the Q, K, V Vectors

The formula is: vector `$\times$` matrix.

**1. Compute Query (Q)**
`$$Q = X \times W^Q = \begin{bmatrix} 1 & 0 & 2 \\ -1 & 2 & 0 \end{bmatrix}$$`
* `$q_{\text{one}} = [1, 0, 2]$`
* `$q_{\text{cat}} = [-1, 2, 0]$`

**2. Compute Key (K)**
`$$K = X \times W^K = \begin{bmatrix} 1 & 2 & 0 \\ -1 & 0 & 2 \end{bmatrix}$$`
* `$k_{\text{one}} = [1, 2, 0]$`  
* `$k_{\text{cat}} = [-1, 0, 2]$`

**3. Compute Value (V)**
`$$V = X \times W^V = \begin{bmatrix} 2 & 0 & 4 \\ -2 & 4 & 0 \end{bmatrix}$$`
* `$v_{\text{one}} = [2, 0, 4]$`
* `$v_{\text{cat}} = [-2, 4, 0]$`

### Step 3: Compute the Attention Scores

This step computes similarity. We take the dot product of **Query** and the transpose of **Key** (`$Q \cdot K^T$`).

`$$
\text{Score} = \begin{bmatrix}
q_{\text{one}} \cdot k_{\text{one}} & q_{\text{one}} \cdot k_{\text{cat}} \\
q_{\text{cat}} \cdot k_{\text{one}} & q_{\text{cat}} \cdot k_{\text{cat}}
\end{bmatrix}
$$`

**The calculation in detail:**

* **One to One**: `$1\times1 + 0\times2 + 2\times0 = \mathbf{1}$`
* **One to Cat**: `$1\times(-1) + 0\times0 + 2\times2 = -1 + 4 = \mathbf{3}$`
* **Cat to One**: `$(-1)\times1 + 2\times2 + 0\times0 = -1 + 4 = \mathbf{3}$`
* **Cat to Cat**: `$(-1)\times(-1) + 2\times0 + 0\times2 = \mathbf{1}$`

**The resulting score matrix:**
`$$
\text{Scores} = \begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}
$$`

The goal of this step is to get raw scores for how important every word is to a given word.

### Step 4: Scaling

To keep the values from getting too large, we divide by `$\sqrt{d_k}$`. Here, `$\sqrt{3} \approx 1.732$`.

`$$
\text{Scaled Scores} = \begin{bmatrix} 1/1.732 & 3/1.732 \\ 3/1.732 & 1/1.732 \end{bmatrix} \approx \begin{bmatrix} 0.58 & 1.73 \\ 1.73 & 0.58 \end{bmatrix}
$$`

### Step 5: Normalization (Softmax)

We want to turn scores into probabilities, so we apply softmax to each row: `$\frac{e^x}{\sum e^x}$`.

**Taking the first row (one) as an example:**
* `$e^{0.58} \approx 1.79$`
* `$e^{1.73} \approx 5.64$`
* Sum `$= 7.43$`
* **Weight on itself**: `$1.79 / 7.43 \approx \mathbf{0.24}$`
* **Weight on cat**: `$5.64 / 7.43 \approx \mathbf{0.76}$`

Computing the second row the same way, we get the final **Attention Matrix**:

`$$
A = \begin{bmatrix}
0.24 & 0.76 \\
0.76 & 0.24
\end{bmatrix}
$$`

> **What it means**: when computing the new vector for "one", the model thinks it should keep 24% of the original meaning and absorb 76% of the information from "cat".

You can think of the normalized result as a probability distribution of how important every word is to a given word.

### Step 6: Weighted Sum (Multiply by V)

Finally, we use these weights to mix the `$V$` vectors.

**1. Compute the new vector for one (`$Z_{\text{one}}$`):**
`$$
\begin{aligned}
Z_{\text{one}} &= 0.24 \cdot v_{\text{one}} + 0.76 \cdot v_{\text{cat}} \\
&= 0.24 \cdot [2, 0, 4] + 0.76 \cdot [-2, 4, 0] \\
&= [0.48, 0, 0.96] + [-1.52, 3.04, 0] \\
&= \mathbf{[-1.04, 3.04, 0.96]}
\end{aligned}
$$`

**2. Compute the new vector for cat (`$Z_{\text{cat}}$`):**
`$$
\begin{aligned}
Z_{\text{cat}} &= 0.76 \cdot v_{\text{one}} + 0.24 \cdot v_{\text{cat}} \\
&= 0.76 \cdot [2, 0, 4] + 0.24 \cdot [-2, 4, 0] \\
&= [1.52, 0, 3.04] + [-0.48, 0.96, 0] \\
&= \mathbf{[1.04, 0.96, 3.04]}
\end{aligned}
$$`

**Comparing the final results:**

The output matrix `$Z$` of the self-attention layer is:
`$$
Z = \begin{bmatrix}
-1.04 & 3.04 & 0.96 \\
1.04 & 0.96 & 3.04
\end{bmatrix}
$$`

* **How one changed**: from `[1, 0, 2]` to `[-1.04, 3.04, 0.96]`. It absorbed a lot of cat's features (note the middle dimension, now 3.04).
* **How cat changed**: from `[-1, 2, 0]` to `[1.04, 0.96, 3.04]`. It also absorbed a lot of one's features (note the third dimension, now 3.04).

This is the mathematical essence of how BERT captures context: by attending to each other, words blend other words' features into their own vectors.

## Computing Self-Attention in Code

The code is much simpler, and it lets us check the hand calculation above.


```python
import numpy as np 
from typing import List, Dict 
```


```python
def softmax(X:np.ndarray):
    '''Apply softmax to each row
    '''
    # p_i  = e^x_i / sum (e^x_ij). j is all items in X_i
    # Multiply numerator and denominator by e^-max(x_i)
    X = np.asarray(X)
    X_max = np.max(X, axis = -1, keepdims=True)
    exp_X = np.exp(X - X_max)
    return exp_X / np.sum(exp_X, axis = -1, keepdims=True)

def self_attention(X: np.ndarray, w_Q: np.ndarray, w_K: np.ndarray, w_V: np.ndarray):
    # 1. Compute Q, K, V
    Q = X @ w_Q
    K = X @ w_K
    V = X @ w_V
    
    # 2. Get dimension d_k for scaling
    d_k = Q.shape[-1]
    
    # 3. Compute attention scores
    attention_scores = Q @ K.T
    
    # 4. Scaling
    scaled_scores = attention_scores / np.sqrt(d_k)
    
    # 5. Softmax normalization gives the attention weight matrix A
    A = softmax(scaled_scores)
    
    # Print intermediate results to compare with the tutorial
    print("--- Check intermediate results ---")
    print(f"Scaled Scores:\n{np.round(scaled_scores, 2)}")
    print(f"\nAttention Matrix (A):\n{np.round(A, 2)}")
    
    # 6. Weighted sum
    return A @ V
```


```python
X = np.array([
    [1, 0, 2], 
    [-1, 2, 0]
], dtype=float)

w_Q = np.array([
    [1, 0, 0],
    [0, 1, 0],
    [0, 0, 1]
])

w_K = np.array([
    [1, 0, 0],
    [0, 0, 1],
    [0, 1, 0]
])

w_V = np.array([
    [2, 0, 0],
    [0, 2, 0],
    [0, 0, 2]
])

print("--- Input ---")
print(f"X:\n{X}")

output = self_attention(X, w_Q, w_K, w_V)

print("\n--- Final output (Z) ---")
print(np.round(output, 2))
```

{{< indentedblock >}}
--- Input ---
X:
[[ 1.  0.  2.]
[-1.  2.  0.]]
--- Check intermediate results ---
Scaled Scores:
[[0.58 1.73]
[1.73 0.58]]

Attention Matrix (A):
[[0.24 0.76]
[0.76 0.24]]

--- Final output (Z) ---
[[-1.04  3.04  0.96]
[ 1.04  0.96  3.04]]
{{< /indentedblock >}}
As you can see, our hand calculation was correct.

## Training a BERT Model

BERT is a Masked Language Model (MLM). What does that mean?

Let's start with the most important question: why do we use BERT? The core reason is that we want to turn a passage, or even a whole article, into context-dependent embeddings. In other words, what we want is the `$Z$` we compute at the end.

As we saw above, to get `$Z$` we need `$X$`, `$W^Q$`, `$W^K$`, `$W^V$`. But these don't come out of nowhere. How do we get them? By training the model.

We first initialize `$W^Q$`, `$W^K$`, `$W^V$` randomly. Then how do we train them?

I used Claude to generate [100 simple English sentences](/files/simple_sentences.txt). First, we collect all the unique words and build a TOKEN-EMBEDDING lookup table, adding a `[MASK]` token. We call this table `$E$`, and it is also randomly initialized.

`$$E \in \mathbb{R}^{m \times d}$$`

where `$m$` is the vocabulary size and `$d$` is the embedding dimension.

### Training Process

Take the first sentence: `the cat sits on the mat`. We mask `sits` to get `the cat [MASK] on the mat`, and use that for training.

After self-attention, this sentence gives us `$Z$`. We focus on `$Z_{\text{mask}}$`, which contains the contextual information.

What we need is for the model to predict the masked word. More precisely, we compute the probability of every word in the vocabulary being the masked word, find the probability of `sits`, compute the loss, and finally backpropagate.

### From `$Z_{\text{mask}}$` to a Prediction

In real BERT training, `$Z_{\text{mask}}$` isn't used for prediction directly. It goes through some processing first. The benefit is that we have more parameters to adjust, which makes the results more accurate.

#### Step 1: Refinement

Once we have `$Z_{\text{mask}}$`, we first refine the features a little:

`$$Z_{\text{refined}} = \text{Activation}(Z_{\text{mask}} \cdot W_{\text{dense}} + b_{\text{dense}})$$`

where:
- `$Z_{\text{mask}} \in \mathbb{R}^{1 \times d}$` (the output vector at the [MASK] position)
- `$W_{\text{dense}} \in \mathbb{R}^{d \times d}$` (dense layer weights)
- `$b_{\text{dense}} \in \mathbb{R}^{1 \times d}$` (dense layer bias)
- Activation is usually GELU or ReLU

The result is `$Z_{\text{refined}} \in \mathbb{R}^{1 \times d}$`.

#### Step 2: Compute the Logits

Now we ask: which word does `$Z_{\text{refined}}$` most resemble?

We compare `$Z_{\text{refined}}$` with every word in the dictionary `$E$`:

`$$\text{Logits} = Z_{\text{refined}} \cdot E^T + b_{\text{vocab}}$$`

where:
- `$E \in \mathbb{R}^{m \times d}$` (the embedding matrix, i.e. the vocabulary table)
- `$E^T \in \mathbb{R}^{d \times m}$` (the transpose of E)
- `$b_{\text{vocab}} \in \mathbb{R}^{1 \times m}$` (vocabulary bias)
- `$\text{Logits} \in \mathbb{R}^{1 \times m}$` (the raw score of each word)

Why multiply by `$E^T$`?

`$E$` is the dictionary (the vectors of all words). `$Z_{\text{refined}}$` is the vector the model "guessed" from context.

`$Z_{\text{refined}} \cdot E^T$` is essentially a dot product, which measures similarity. The model is asking: "Does this vector I guessed look like `cat` in the dictionary? Like `sits`? Like `mat`?"

`$b_{\text{vocab}}$` is useful here because some words are simply very common, such as an, the, a, and for. It plays a role similar to a prior probability in Bayesian statistics.

#### Step 3: Compute the Probability Distribution

Apply softmax to the logits to get a probability distribution:

`$$P = \text{softmax}(\text{Logits}) = \frac{e^{\text{Logits}_i}}{\sum_{j=1}^{m} e^{\text{Logits}_j}}$$`

Each value in `$P$` is now the probability that the corresponding word is the masked one, and all the probabilities sum to 1.

#### Step 4: Compute the Loss

We use cross-entropy loss. Suppose the correct answer `sits` has index `$k$` in the vocabulary:

`$$\text{Loss} = -\log(P_k)$$`

This is just the negative log-likelihood. Only the probability of the correct answer matters.

### Backpropagation: Updating All Parameters

After computing the loss, we update all parameters through backpropagation. The parameters to update are:

| Parameter | Shape | Purpose |
|------|------|------|
| `$E$` | `$m \times d$` | Embedding matrix, the word vector lookup table |
| `$W^Q$` | `$d \times d$` | Computes Query |
| `$W^K$` | `$d \times d$` | Computes Key |
| `$W^V$` | `$d \times d$` | Computes Value |
| `$W_{\text{dense}}$` | `$d \times d$` | Refinement layer weights |
| `$b_{\text{dense}}$` | `$1 \times d$` | Refinement layer bias |
| `$b_{\text{vocab}}$` | `$1 \times m$` | Vocabulary bias |

Note: the `$E^T$` used to compute the logits is just the transpose of the embedding matrix, not an extra parameter. This is called **weight tying**: the input and output share the same set of word vectors.

The update rule (gradient descent):

`$$\theta \leftarrow \theta - \eta \cdot \frac{\partial \text{Loss}}{\partial \theta}$$`

where `$\theta$` is any parameter and `$\eta$` is the learning rate.

### Training Loop

Repeat these steps until the loss converges:
1. Pick a random sentence
2. Mask a random word and record the correct answer
3. Forward pass:
{{< indentedblock >}}
- Look up the embedding matrix to get X
- Compute self-attention to get Z
- Take Z_mask and refine it to get Z_refined
- Take the dot product with E^T to get the logits
- Apply softmax to get the probability distribution
{{< /indentedblock >}}
4. Compute the loss
5. Backpropagation: compute gradients for all parameters
6. Update the parameters

Once training is done, the model has learned to predict masked words from context, and the embedding matrix and self-attention parameters have all become meaningful.

## Training Code

Now let's write the code. Because computing gradients requires matrix calculus, we'll skip the math for now and let PyTorch differentiate automatically. In a later, more advanced version, we'll write out the gradient at every step.


```python
import torch 
import re 
import torch.nn as nn

# Set the random seed
torch.manual_seed(42)
np.random.seed(42)
```


```python
def load_data(filename:str):
    with open(filename, 'r', encoding='utf-8') as f:
        text = f.read().lower() # convert to lowercase
    
    # Remove punctuation, keep only words
    text = re.sub(r'[^\w\s]', '', text) 
    sentences = text.strip().split('\n')

    # Build the vocabulary
    words = text.split()
    unique_words = sorted(list(set(words)))
    unique_words += ['[MASK]'] 

    word2id = {w:i for i, w in enumerate(unique_words)}
    id2word = {i:w for i, w in enumerate(unique_words)}

    return sentences, word2id, id2word 

sentences, word2id, id2word = load_data('data/simple_sentences.txt')
vocab_size = len(word2id)

print(f"Vocabulary size: {vocab_size}")
print(f"All words: {list(word2id.keys())}")
```

{{< indentedblock >}}
Vocabulary size: 89
All words: ['a', 'an', 'apple', 'at', 'ball', 'barks', 'bed', 'bench', 'bird', 'book', 'boy', 'branch', 'bread', 'by', 'cat', 'catches', 'chair', 'chases', 'child', 'clouds', 'coffee', 'digs', 'dog', 'doll', 'door', 'drinks', 'east', 'eats', 'fire', 'fish', 'flies', 'float', 'from', 'garden', 'girl', 'grass', 'hide', 'hides', 'hill', 'house', 'in', 'juice', 'jumps', 'man', 'mat', 'meat', 'milk', 'moon', 'mouse', 'night', 'on', 'over', 'paper', 'park', 'plays', 'reads', 'rises', 'river', 'rock', 'runs', 'school', 'sea', 'seed', 'sets', 'shine', 'shines', 'sings', 'sits', 'sky', 'sleeps', 'stars', 'store', 'sun', 'swims', 'table', 'tea', 'the', 'to', 'tree', 'under', 'walks', 'wall', 'watches', 'water', 'west', 'window', 'with', 'woman', '[MASK]']
{{< /indentedblock >}}
```python
class MiniBert(nn.Module):
    def __init__(self, vocab_size:int, d_model:int):
        super().__init__()
        # Shrink the initialization variance: multiply by 0.01 or 0.1
        scale = 0.01

        # 1. Token embedding table
        self.E = nn.Parameter(
            torch.randn(vocab_size, d_model) * scale
        )
        # Note that E is ordered: it follows the order in word2id
        # because later we use input_ids = [word2id[w] for w in words]

        # 2. Attention weights
        self.W_Q = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )
        self.W_K = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )
        self.W_V = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )

        # 3. MLM head intermediate mapping
        self.W_dense = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )
        self.b_dense = nn.Parameter(
            torch.zeros(d_model)
        )

        # 4. vocab bias (embedding weights are shared)
        self.b_vocab = nn.Parameter(
            torch.zeros(vocab_size)
        )

        self.dropout = nn.Dropout(p=0.1) # BERT's standard is 0.1 (10%)
        self.layer_norm = nn.LayerNorm(d_model)
    
    def bert_forward(self, input_ids):
        X = self.E[input_ids] # Shape: [seq_len, d_model]

        # 2. Compute Q, K, V
        Q = X @ self.W_Q # Shape: [seq_len, d_model]
        K = X @ self.W_K # Shape: [seq_len, d_model]
        V = X @ self.W_V # Shape: [seq_len, d_model]

        # 3. Self-attention computation
        d_k = Q.shape[-1]
        # transpose(-2, -1) swaps the second-to-last and last dimensions
        # This is to handle torch batches later. Here it is essentially Q @ K.T
        scores = Q @ K.transpose(-2, -1)
        # scores = Q @ K.T 
        # Shape: [seq_len, seq_len]
        scaled_scores = scores/torch.sqrt(torch.tensor(d_k)) 
        A = torch.softmax(scaled_scores, dim = -1) # Shape: [seq_len, seq_len]

        Z = A @ V # (seq_len, d_model)

        # Apply dropout to the attention output
        Z = self.dropout(Z) # 

        # Residual connection + LayerNorm
        # The essence of the formula: Output = Norm(Input + Attention(Input))
        # This gives gradients a "highway" to flow straight back to the input
        Z = self.layer_norm(Z + X) # (seq_len, d_model)

        # 4. Refinement (Dense Layer + Activation)
        # Z_refined = GELU(Z * W + b)
        # Shape: (seq_len, d_model)
        Z_refined = torch.nn.functional.gelu(Z @ self.W_dense + self.b_dense)
        
        # 5. Output Logits (Weight Tying)
        # Reuse the transpose of E for prediction
        # E follows the order of word2id, so logits do too
        logits = Z_refined @ self.E.T + self.b_vocab # Shape: (seq_len, vocab_size)
        
        return logits, A
```


```python
def train(vocab_size:int, d_model:int, learning_rate:float, epoches:int):
    model = MiniBert(vocab_size=vocab_size, d_model=d_model)
    optimizer = torch.optim.Adam(model.parameters(), lr = learning_rate)

    for epoch in range(epoches):
        total_loss = 0 
        for sent in sentences:
            words = sent.split()
            if len(words) < 2: continue # skip sentences with fewer than two words

            # 1. Convert words to IDs
            input_ids = [word2id[w] for w in words]
            
            # 2. Pick a random position to mask
            mask_pos = np.random.randint(0, len(words))
            target_word_id = input_ids[mask_pos] # the correct answer
            
            # 3. Replace this position in the input with [MASK]
            input_ids[mask_pos] = word2id['[MASK]']
            
            # Convert to a tensor and feed it to the model
            input_tensor = torch.tensor(input_ids) 

            # --- Forward pass ---
            optimizer.zero_grad() # clear gradients from the previous step
            
            logits, _ = model.bert_forward(input_tensor)

            # ==========================================
            #   Loss computation starts
            # ==========================================

            # 1. Locate the position: we only care about the prediction at [MASK]
            # mask_logits is a long vector holding the score of each word
            mask_logits = logits[mask_pos] 
            
            # 2. Manual softmax: turn scores into probabilities (0.0 ~ 1.0)
            # dim=0 means normalizing within this one vector
            probs = torch.softmax(mask_logits, dim=0)
            
            # 3. Locate the answer: pull out the probability of the "correct answer"
            # e.g. if target_word_id is 5, we look at the probability at index 5
            target_prob = probs[target_word_id]
            
            # 4. Compute the loss: -log(probability)
            # cross entropy loss: - sum (y_i * log(p_i))
            # The closer the probability is to 1, the closer its log is to 0 and the smaller the loss
            # Add a tiny 1e-9 so log doesn't fail when target_prob is 0
            loss = -torch.log(target_prob + 1e-9)

            # ==========================================
            #   Loss computation ends
            # ==========================================

            # --- Backpropagation & parameter update ---
            loss.backward()  # automatically computes gradients for W_Q, E and all other parameters
            optimizer.step() # automatically performs param -= lr * grad
            
            total_loss += loss.item()

        if epoch % 50 == 0:
            print(f"Epoch {epoch}, Loss: {total_loss/len(sentences):.4f}")
        
    print("Training complete!")
    return model 
```


```python
trained_model = train(
    vocab_size=vocab_size, 
    d_model=128, 
    learning_rate=0.001, 
    epoches=500
)
```

{{< indentedblock >}}
Epoch 0, Loss: 3.8556
Epoch 50, Loss: 1.2090
Epoch 100, Loss: 0.6556
Epoch 150, Loss: 0.2926
Epoch 200, Loss: 0.2074
Epoch 250, Loss: 0.1870
Epoch 300, Loss: 0.1895
Epoch 350, Loss: 0.2070
Epoch 400, Loss: 0.0788
Epoch 450, Loss: 0.1339
Training complete!
{{< /indentedblock >}}
There is quite a lot worth discussing here. First, the explanation above only used `$Z_\text{mask}$`, but the training code uses all of `$Z$`. Why?

- GPUs compute in parallel, so computing only `$Z_\text{mask}$` versus all of `$Z$` makes no significant difference in compute.
- In real BERT training, multiple tokens are masked at random, not just one.
- In real BERT training, self-attention has many layers, such as 12, not just one. The input to the second layer is `$Z$`, not `$Z_\text{mask}$`.
We also used dropout: `Z = self.dropout(Z)`. This is easy to understand. `$Z$` has dimension `$m \times d$`. Dropout means that every element, that is, every number in every row (every token), has a 10% chance of becoming 0 (this is a tunable parameter). Then, for each row, we need the expected value to be the same before and after dropout, so the other numbers must change too. All it takes is dividing each number by `$0.9$`. This is called inverted dropout. What is it good for? It forces the model to do its best to predict well even when some data is missing.

We also used `Z = self.layer_norm(Z + X)`. Its essence is Output = Norm(Input + Attention(Input)). This is the key idea of the great Kaiming He's famous ResNet paper, and it can significantly improve how well the model fits.

We can also see that the loss is generally going down, with occasional bumps. That's normal: the masked word is random, and sometimes it's a hard one.

Now let's test the model with a few sentences:

- The man eats the MASK
- The man read the MASK
- The man MASK the book

Note that these sentences don't appear in the training set, but all of their words were seen during training. Let's see whether the model can predict the right word.


```python
def predict(model:MiniBert, sentence:str, word2id:Dict, id2word:Dict):
    # --- 1. Preparation ---
    model.eval() # turn off dropout

    words = sentence.split()
    try:
        mask_idx = words.index('[MASK]')
    except ValueError:
        print(f"Error: no [MASK] found in sentence '{sentence}'")
        return
    
    input_ids = [word2id.get(w,0) for w in words]
    input_tensor = torch.tensor([input_ids]) # convert to a tensor and add a batch dimension: [seq_len] -> [1, seq_len]

    # --- 2. Model inference ---
    with torch.no_grad(): # no gradients needed for prediction, saves memory
        logits, _ = model.bert_forward(input_tensor)
    
    # --- 3. Extract results ---
    # logits shape: [batch=1, seq_len, vocab_size]
    # We only care about the prediction at the [MASK] position
    # E follows the order of word2id, so logits do too
    mask_logits = logits[0, mask_idx, :] # Shape: (1, 1, vocab_size)

    probs = torch.softmax(mask_logits, dim = -1)

    # Take the 5 most probable words
    top_k = torch.topk(probs, k=5)
    top_ids = top_k.indices.tolist()
    top_values = top_k.values.tolist()

    # --- 4. Print results ---
    print(f"\n📝 Input sentence: {sentence}")
    print(f"📍 [MASK] position: word {mask_idx}")
    print("🤖 Model predictions:")
    print("-" * 30)
    for i in range(len(top_ids)):
        word = id2word[top_ids[i]]
        score = top_values[i]
        print(f"  {i+1}. {word:<10} (confidence: {score:.2%})")
    print("-" * 30)
```


```python
# Test case 1: the object
# Expected: eats should be followed by food (apple, fish, meat)
predict(trained_model, "the man eats the [MASK]", word2id, id2word)
```

{{< indentedblock >}}
📝 Input sentence: the man eats the [MASK]
📍 [MASK] position: word 4
🤖 Model predictions:
------------------------------
1. meat       (confidence: 99.51%)
2. ball       (confidence: 0.31%)
3. woman      (confidence: 0.06%)
4. bread      (confidence: 0.05%)
5. fish       (confidence: 0.02%)
------------------------------
{{< /indentedblock >}}
```python
# Test case 2: 
predict(trained_model, "the man read the [MASK]", word2id, id2word)
```

{{< indentedblock >}}
📝 Input sentence: the man read the [MASK]
📍 [MASK] position: word 4
🤖 Model predictions:
------------------------------
1. book       (confidence: 47.85%)
2. meat       (confidence: 20.08%)
3. house      (confidence: 11.64%)
4. store      (confidence: 7.70%)
5. bread      (confidence: 3.66%)
------------------------------
{{< /indentedblock >}}
```python
# Test case 3: the verb / grammar
# Expected: an action between man and book (reads, likes, buys, sees)
predict(trained_model, "the man [MASK] the book", word2id, id2word)
```

{{< indentedblock >}}
📝 Input sentence: the man [MASK] the book
📍 [MASK] position: word 2
🤖 Model predictions:
------------------------------
1. man        (confidence: 71.53%)
2. plays      (confidence: 22.49%)
3. woman      (confidence: 5.23%)
4. over       (confidence: 0.59%)
5. cat        (confidence: 0.08%)
------------------------------
{{< /indentedblock >}}
The first two are decent, but the third is mediocre.

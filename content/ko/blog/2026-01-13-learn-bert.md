---
title: "간단한 BERT를 처음부터 학습시키기"
date: 2026-02-01
author: "Hongtao Hao"
slug: bert
draft: false
toc: true
tags: llm
---

*이 글은 [중국어 원문](/cn/2026/02/01/bert/)을 AI로 번역한 것입니다.*


BERT의 역할은 문맥에 따라 달라지는 벡터 표현을 얻는 것입니다. 중국어로 예를 들어 보겠습니다.

- 「你来就来，还带礼物。你几个意思啊？」 ("그냥 오면 되지 선물까지 들고 오다니. 이게 무슨 *뜻*이야?")
- 「别多想。我就意思一下」 ("깊게 생각하지 마. 그냥 작은 *성의*야.")
- 「我看不懂这句话里这个词是什么意思」 ("이 문장에서 이 단어가 무슨 *의미*인지 모르겠어.")
- 「你这么说就没意思了啊」 ("그렇게 말하면 *재미*없지.")

보시다시피 이 문장들에 나오는 「意思」(yìsi, 기본 뜻은 '의미')는 문장마다 뜻이 다릅니다. 그러니 같은 단어라고 해서 항상 똑같은 고정 벡터를 줄 수는 없습니다.

문맥에 따른 벡터 표현이란, 같은 단어라도 문맥이 다르면 벡터 표현도 달라지기를 바란다는 뜻입니다. 어떻게 하면 될까요? 바로 '어텐션 메커니즘'이 필요합니다. 그 유명한 논문 [Attention is all you need](https://arxiv.org/abs/1706.03762)에 나온 것입니다. 이 논문에서 제안한 Transformer 구조에는 Encoder와 Decoder가 모두 있지만, BERT는 Encoder만 사용합니다.

학습을 시작하기 전에 '글자-벡터' 조회 테이블을 만들어야 합니다. 이하 '어휘표'라고 부르겠습니다. 모든 글자를 한곳에 모아야 합니다. 처음에는 벡터를 무작위로 배정해도 됩니다. 예를 들어 「你」('너')의 벡터는 `[0.1, -0.5, 0.9]` 같은 식입니다. 물론 실제 학습에서는 차원이 훨씬 높지만, 여기서는 설명이 목적이므로 단순하게 하겠습니다. 이 단계에서는 같은 글자의 벡터 표현이 항상 같다는 점에 유의하세요.

BERT 학습의 핵심은 이렇습니다. 먼저 문장을 하나 무작위로 고릅니다. 예를 들어 「你这么说就没意思了啊」를 골랐다면, 글자 하나, 예컨대 「说」('말하다')를 가립니다. 「你这么 MASK 就没意思了啊」. 여기서 MASK도 하나의 글자로 취급합니다.

1. 각 글자는 조회 테이블에서 벡터 표현을 얻습니다.
2. 위치 표현을 더합니다. 즉, 각 글자의 위치를 모델에 알려 줍니다.
3. 여러 층의 Self-Attention을 거쳐 각 글자의 새로운 벡터 표현을 얻습니다. 이 부분은 바로 다음에 설명합니다.
4. MASK 글자의 출력 벡터를 분류기에 통과시키면, 어휘표의 각 글자가 가려진 글자일 확률을 얻습니다.

참고로 「意思」는 한 단어이므로 원래는 나누지 않는 것이 맞지만, 중국어 단어 분리는 어렵고 오류도 잦습니다. BERT의 강점은 「意」와 「思」가 따로 입력되더라도, Attention을 거치면 「意」의 벡터가 「思」의 정보를 흡수해 「意思」라는 개념의 벡터 표현에 가까워진다는 데 있습니다.

## 손으로 계산하는 Self-Attention

Self-Attention이 실제로 어떻게 계산되는지 이해하기 위해, 복잡한 공식은 잠시 접어 두고 가장 간단한 예를 들어 보겠습니다.

**상황 설정:**
* 입력은 영어 단어 두 개뿐입니다: **one cat**.
* 벡터 차원(`$d_{model}$`)은 **3**이라고 가정합니다.
* 입력 벡터(`$X$`)는 다음과 같습니다:
{{< indentedblock >}}
- one: `[1, 0, 2]`
- cat: `[-1, 2, 0]`
{{< /indentedblock >}}
즉:

`$$ X = \begin{bmatrix} 1 & 0 & 2 \\ -1 &2 & 0 \end{bmatrix} $$`

### 1단계: 가중치 행렬 준비 (Q, K, V)

Self-Attention에는 세 개의 가중치 행렬 `$W^Q, W^K, W^V$`가 필요합니다. 손으로 계산하기 쉽도록, 모델이 현재까지 학습한 가중치 행렬이 아래와 같다고 가정하겠습니다. 설명을 위해 일부러 간단한 정수 행렬로 만들었습니다:

`$$
W^Q = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \quad
W^K = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}, \quad
W^V = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}
$$`

### 2단계: Q, K, V 벡터 계산

계산 공식은 벡터 `$\times$` 행렬입니다.

**1. Query (Q) 계산**
`$$Q = X \times W^Q = \begin{bmatrix} 1 & 0 & 2 \\ -1 & 2 & 0 \end{bmatrix}$$`
* `$q_{\text{one}} = [1, 0, 2]$`
* `$q_{\text{cat}} = [-1, 2, 0]$`

**2. Key (K) 계산**
`$$K = X \times W^K = \begin{bmatrix} 1 & 2 & 0 \\ -1 & 0 & 2 \end{bmatrix}$$`
* `$k_{\text{one}} = [1, 2, 0]$`  
* `$k_{\text{cat}} = [-1, 0, 2]$`

**3. Value (V) 계산**
`$$V = X \times W^V = \begin{bmatrix} 2 & 0 & 4 \\ -2 & 4 & 0 \end{bmatrix}$$`
* `$v_{\text{one}} = [2, 0, 4]$`
* `$v_{\text{cat}} = [-2, 4, 0]$`

### 3단계: 어텐션 점수(Attention Score) 계산

이 단계에서는 유사도를 계산합니다. **Query**와 **Key**의 전치를 내적합니다(`$Q \cdot K^T$`).

`$$
\text{Score} = \begin{bmatrix}
q_{\text{one}} \cdot k_{\text{one}} & q_{\text{one}} \cdot k_{\text{cat}} \\
q_{\text{cat}} \cdot k_{\text{one}} & q_{\text{cat}} \cdot k_{\text{cat}}
\end{bmatrix}
$$`

**구체적인 계산 과정:**

* **One → One**: `$1\times1 + 0\times2 + 2\times0 = \mathbf{1}$`
* **One → Cat**: `$1\times(-1) + 0\times0 + 2\times2 = -1 + 4 = \mathbf{3}$`
* **Cat → One**: `$(-1)\times1 + 2\times2 + 0\times0 = -1 + 4 = \mathbf{3}$`
* **Cat → Cat**: `$(-1)\times(-1) + 2\times0 + 0\times2 = \mathbf{1}$`

**점수 행렬:**
`$$
\text{Scores} = \begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}
$$`

이 단계의 목적은 어떤 단어에 대해 모든 단어가 얼마나 중요한지를 나타내는 원점수를 얻는 것입니다.

### 4단계: 스케일링 (Scaling)

값이 너무 커지는 것을 막기 위해 `$\sqrt{d_k}$`로 나눕니다. 여기서는 `$\sqrt{3} \approx 1.732$`입니다.

`$$
\text{Scaled Scores} = \begin{bmatrix} 1/1.732 & 3/1.732 \\ 3/1.732 & 1/1.732 \end{bmatrix} \approx \begin{bmatrix} 0.58 & 1.73 \\ 1.73 & 0.58 \end{bmatrix}
$$`

### 5단계: 정규화 (Softmax)

점수를 확률로 바꿔야 하므로 각 행에 Softmax를 적용합니다: `$\frac{e^x}{\sum e^x}$`.

**첫 번째 행(one)을 예로 들면:**
* `$e^{0.58} \approx 1.79$`
* `$e^{1.73} \approx 5.64$`
* 합계 `$= 7.43$`
* **자기 자신에 대한 가중치**: `$1.79 / 7.43 \approx \mathbf{0.24}$`
* **cat에 대한 가중치**: `$5.64 / 7.43 \approx \mathbf{0.76}$`

두 번째 행도 같은 방식으로 계산하면 최종 **Attention Matrix**를 얻습니다:

`$$
A = \begin{bmatrix}
0.24 & 0.76 \\
0.76 & 0.24
\end{bmatrix}
$$`

> **의미 해석**: "one"의 새 벡터를 계산할 때, 모델은 원래 의미를 24% 유지하고 "cat"의 정보를 76% 흡수해야 한다고 판단합니다.

정규화한 결과는 어떤 단어에 대해 모든 단어가 갖는 중요도의 확률 분포로 이해할 수 있습니다.

### 6단계: 가중합 (Multiply by V)

마지막으로, 계산한 가중치로 `$V$` 벡터를 섞습니다.

**1. one의 새 벡터 계산 (`$Z_{\text{one}}$`):**
`$$
\begin{aligned}
Z_{\text{one}} &= 0.24 \cdot v_{\text{one}} + 0.76 \cdot v_{\text{cat}} \\
&= 0.24 \cdot [2, 0, 4] + 0.76 \cdot [-2, 4, 0] \\
&= [0.48, 0, 0.96] + [-1.52, 3.04, 0] \\
&= \mathbf{[-1.04, 3.04, 0.96]}
\end{aligned}
$$`

**2. cat의 새 벡터 계산 (`$Z_{\text{cat}}$`):**
`$$
\begin{aligned}
Z_{\text{cat}} &= 0.76 \cdot v_{\text{one}} + 0.24 \cdot v_{\text{cat}} \\
&= 0.76 \cdot [2, 0, 4] + 0.24 \cdot [-2, 4, 0] \\
&= [1.52, 0, 3.04] + [-0.48, 0.96, 0] \\
&= \mathbf{[1.04, 0.96, 3.04]}
\end{aligned}
$$`

**최종 결과 비교:**

Self-Attention 층의 출력 행렬 `$Z$`는 다음과 같습니다:
`$$
Z = \begin{bmatrix}
-1.04 & 3.04 & 0.96 \\
1.04 & 0.96 & 3.04
\end{bmatrix}
$$`

* **one의 변화**: `[1, 0, 2]`에서 `[-1.04, 3.04, 0.96]`으로 바뀌었습니다. cat의 특징을 많이 흡수했습니다(특히 가운데 차원이 3.04가 되었습니다).
* **cat의 변화**: `[-1, 2, 0]`에서 `[1.04, 0.96, 3.04]`로 바뀌었습니다. 마찬가지로 one의 특징을 많이 흡수했습니다(특히 세 번째 차원이 3.04가 되었습니다).

이것이 BERT가 문맥을 파악하는 능력의 수학적 본질입니다. 서로에게 주의를 기울이면서 다른 단어의 특징을 자신의 벡터에 녹여 넣는 것입니다.

## 코드로 Self-Attention 계산하기

코드로 쓰면 훨씬 간단합니다. 위에서 손으로 계산한 결과가 맞는지도 함께 확인해 보겠습니다.


```python
import numpy as np 
from typing import List, Dict 
```


```python
def softmax(X:np.ndarray):
    '''각 행에 softmax 적용
    '''
    # p_i  = e^x_i / sum (e^x_ij). j is all items in X_i
    # 분자와 분모에 똑같이 e^-max(x_i)를 곱함
    X = np.asarray(X)
    X_max = np.max(X, axis = -1, keepdims=True)
    exp_X = np.exp(X - X_max)
    return exp_X / np.sum(exp_X, axis = -1, keepdims=True)

def self_attention(X: np.ndarray, w_Q: np.ndarray, w_K: np.ndarray, w_V: np.ndarray):
    # 1. Q, K, V 계산
    Q = X @ w_Q
    K = X @ w_K
    V = X @ w_V
    
    # 2. 스케일링에 쓸 차원 d_k 구하기
    d_k = Q.shape[-1]
    
    # 3. 어텐션 점수 계산
    attention_scores = Q @ K.T
    
    # 4. 스케일링
    scaled_scores = attention_scores / np.sqrt(d_k)
    
    # 5. Softmax 정규화로 어텐션 가중치 행렬 A 얻기
    A = softmax(scaled_scores)
    
    # 튜토리얼과 비교하기 위해 중간 결과 출력
    print("--- 중간 결과 확인 ---")
    print(f"Scaled Scores:\n{np.round(scaled_scores, 2)}")
    print(f"\nAttention Matrix (A):\n{np.round(A, 2)}")
    
    # 6. 가중합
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

print("--- 입력 ---")
print(f"X:\n{X}")

output = self_attention(X, w_Q, w_K, w_V)

print("\n--- 최종 출력 (Z) ---")
print(np.round(output, 2))
```

{{< indentedblock >}}
--- 입력 ---
X:
[[ 1.  0.  2.]
[-1.  2.  0.]]
--- 중간 결과 확인 ---
Scaled Scores:
[[0.58 1.73]
[1.73 0.58]]

Attention Matrix (A):
[[0.24 0.76]
[0.76 0.24]]

--- 최종 출력 (Z) ---
[[-1.04  3.04  0.96]
[ 1.04  0.96  3.04]]
{{< /indentedblock >}}
위에서 손으로 계산한 결과가 맞다는 것을 확인할 수 있습니다.

## BERT 모델 학습

BERT는 Masked Language Model (MLM)입니다. 무슨 뜻일까요?

가장 중요한 질문부터 해 봅시다. 우리는 왜 BERT를 쓸까요? 핵심 이유는 한 단락, 나아가 글 전체를 문맥이 반영된 Embedding으로 바꾸고 싶기 때문입니다. 다시 말해 우리에게 필요한 것은 마지막에 계산해 낸 `$Z$`입니다.

위에서 보았듯이 `$Z$`를 얻으려면 `$X$`, `$W^Q$`, `$W^K$`, `$W^V$`가 필요합니다. 하지만 이것들은 저절로 생기지 않습니다. 어떻게 얻을까요? 모델 학습을 통해서입니다.

먼저 `$W^Q$`, `$W^K$`, `$W^V$`를 무작위로 초기화합니다. 그러면 어떻게 학습시킬까요?

저는 Claude로 [간단한 영어 문장 100개](/files/simple_sentences.txt)를 만들었습니다. 먼저 중복 없이 모든 단어를 모아 TOKEN-EMBEDDING 조회 테이블을 만들고, 여기에 `[MASK]`를 추가합니다. 이 테이블을 `$E$`라고 부르며, 역시 무작위로 초기화합니다.

`$$E \in \mathbb{R}^{m \times d}$$`

여기서 `$m$`은 어휘표의 크기이고 `$d$`는 embedding의 차원입니다.

### 학습 과정

첫 번째 문장 `the cat sits on the mat`를 보겠습니다. `sits`를 가려 `the cat [MASK] on the mat`로 만든 뒤 학습에 사용합니다.

이 문장이 Self-Attention 계산을 거치면 `$Z$`를 얻습니다. 그중 문맥 정보를 담고 있는 `$Z_{\text{mask}}$`에 주목합니다.

우리가 할 일은 가려진 단어가 무엇인지 모델이 예측하게 하는 것입니다. 정확히 말하면, 어휘표의 각 단어가 가려진 단어일 확률을 계산하고, `sits`의 확률을 찾아 loss를 계산한 다음, 마지막으로 역전파합니다.

### `$Z_{\text{mask}}$`에서 예측까지

실제 BERT 학습에서는 `$Z_{\text{mask}}$`를 곧바로 예측에 쓰지 않고 몇 가지 처리를 거칩니다. 이렇게 하면 조절할 수 있는 파라미터가 늘어나 결과가 더 정확해진다는 장점이 있습니다.

#### 1단계: 특징 정리 (Refinement)

`$Z_{\text{mask}}$`를 얻은 뒤, 먼저 특징을 조금 정리합니다:

`$$Z_{\text{refined}} = \text{Activation}(Z_{\text{mask}} \cdot W_{\text{dense}} + b_{\text{dense}})$$`

여기서:
- `$Z_{\text{mask}} \in \mathbb{R}^{1 \times d}$` ([MASK] 위치의 출력 벡터)
- `$W_{\text{dense}} \in \mathbb{R}^{d \times d}$` (완전 연결층 가중치)
- `$b_{\text{dense}} \in \mathbb{R}^{1 \times d}$` (완전 연결층 편향)
- Activation은 보통 GELU 또는 ReLU입니다

최종 결과는 `$Z_{\text{refined}} \in \mathbb{R}^{1 \times d}$`입니다.

#### 2단계: Logits 계산

이제 `$Z_{\text{refined}}$`가 어떤 단어와 가장 닮았는지 살펴볼 차례입니다.

`$Z_{\text{refined}}$`를 사전 `$E$`의 모든 단어와 비교합니다:

`$$\text{Logits} = Z_{\text{refined}} \cdot E^T + b_{\text{vocab}}$$`

여기서:
- `$E \in \mathbb{R}^{m \times d}$` (Embedding Matrix, 즉 어휘표)
- `$E^T \in \mathbb{R}^{d \times m}$` (E의 전치)
- `$b_{\text{vocab}} \in \mathbb{R}^{1 \times m}$` (어휘표 편향)
- `$\text{Logits} \in \mathbb{R}^{1 \times m}$` (각 단어의 원점수)

왜 `$E^T$`를 곱할까요?

`$E$`는 사전(모든 단어의 벡터)입니다. `$Z_{\text{refined}}$`는 모델이 문맥을 보고 '추측'한 벡터입니다.

`$Z_{\text{refined}} \cdot E^T$`는 본질적으로 내적(Dot Product), 즉 유사도 계산입니다. 모델은 이렇게 묻고 있는 셈입니다. "내가 추측한 이 벡터가 사전의 `cat`과 닮았나? `sits`와는? `mat`과는?"

`$b_{\text{vocab}}$`가 여기서 유용한 이유는 an, the, a, for처럼 원래 자주 나오는 단어가 있기 때문입니다. 베이즈 통계의 사전 확률과 비슷한 역할을 합니다.

#### 3단계: 확률 분포 계산

logits에 softmax를 적용해 확률 분포를 얻습니다:

`$$P = \text{softmax}(\text{Logits}) = \frac{e^{\text{Logits}_i}}{\sum_{j=1}^{m} e^{\text{Logits}_j}}$$`

이제 `$P$`의 각 값은 해당 단어가 가려진 단어일 확률을 나타내며, 모든 확률의 합은 1입니다.

#### 4단계: Loss 계산

교차 엔트로피 손실을 사용합니다. 정답 `sits`의 어휘표 인덱스가 `$k$`라고 하면:

`$$\text{Loss} = -\log(P_k)$$`

이것은 음의 로그 우도이며, 정답의 확률만 봅니다.

### 역전파: 모든 파라미터 업데이트

Loss를 계산한 뒤에는 역전파로 모든 파라미터를 업데이트합니다. 업데이트할 파라미터는 다음과 같습니다:

| 파라미터 | 형태 | 역할 |
|------|------|------|
| `$E$` | `$m \times d$` | Embedding Matrix, 단어 벡터 조회 테이블 |
| `$W^Q$` | `$d \times d$` | Query 계산 |
| `$W^K$` | `$d \times d$` | Key 계산 |
| `$W^V$` | `$d \times d$` | Value 계산 |
| `$W_{\text{dense}}$` | `$d \times d$` | 특징 정리층 가중치 |
| `$b_{\text{dense}}$` | `$1 \times d$` | 특징 정리층 편향 |
| `$b_{\text{vocab}}$` | `$1 \times m$` | 어휘표 편향 |

참고: Logits를 계산할 때 쓰는 `$E^T$`는 Embedding Matrix의 전치일 뿐, 별도의 파라미터가 아닙니다. 이를 **weight tying**(가중치 공유)이라고 하며, 입력과 출력이 같은 단어 벡터를 공유합니다.

업데이트 규칙(경사 하강법):

`$$\theta \leftarrow \theta - \eta \cdot \frac{\partial \text{Loss}}{\partial \theta}$$`

여기서 `$\theta$`는 임의의 파라미터, `$\eta$`는 학습률입니다.

### 학습 루프

Loss가 수렴할 때까지 다음 단계를 반복합니다:
1. 문장을 하나 무작위로 고릅니다
2. 단어 하나를 무작위로 가리고 정답을 기록합니다
3. 순전파:
{{< indentedblock >}}
- Embedding Matrix를 조회해 X를 얻습니다
- Self-Attention을 계산해 Z를 얻습니다
- Z_mask를 꺼내 특징을 정리해 Z_refined를 얻습니다
- E^T와 내적해 Logits를 얻습니다
- Softmax로 확률 분포를 얻습니다
{{< /indentedblock >}}
4. Loss를 계산합니다
5. 역전파: 모든 파라미터의 기울기를 계산합니다
6. 파라미터를 업데이트합니다

학습이 끝나면 모델은 문맥을 보고 가려진 단어를 예측할 수 있게 되고, Embedding Matrix와 Self-Attention 파라미터도 모두 의미 있는 값을 갖게 됩니다.

## 학습 코드

이제 실제로 코드를 작성해 보겠습니다. 기울기를 계산하려면 행렬 미분이 필요하므로, 일단 수학은 제쳐 두고 PyTorch의 자동 미분을 사용하겠습니다. 이후 심화편에서는 각 단계의 기울기를 직접 써 보겠습니다.


```python
import torch 
import re 
import torch.nn as nn

# 랜덤 시드 설정
torch.manual_seed(42)
np.random.seed(42)
```


```python
def load_data(filename:str):
    with open(filename, 'r', encoding='utf-8') as f:
        text = f.read().lower() # 모두 소문자로 변환
    
    # 문장 부호를 제거하고 단어만 남김
    text = re.sub(r'[^\w\s]', '', text) 
    sentences = text.strip().split('\n')

    # 어휘표 만들기
    words = text.split()
    unique_words = sorted(list(set(words)))
    unique_words += ['[MASK]'] 

    word2id = {w:i for i, w in enumerate(unique_words)}
    id2word = {i:w for i, w in enumerate(unique_words)}

    return sentences, word2id, id2word 

sentences, word2id, id2word = load_data('data/simple_sentences.txt')
vocab_size = len(word2id)

print(f"어휘표 크기: {vocab_size}")
print(f"모든 단어: {list(word2id.keys())}")
```

{{< indentedblock >}}
어휘표 크기: 89
모든 단어: ['a', 'an', 'apple', 'at', 'ball', 'barks', 'bed', 'bench', 'bird', 'book', 'boy', 'branch', 'bread', 'by', 'cat', 'catches', 'chair', 'chases', 'child', 'clouds', 'coffee', 'digs', 'dog', 'doll', 'door', 'drinks', 'east', 'eats', 'fire', 'fish', 'flies', 'float', 'from', 'garden', 'girl', 'grass', 'hide', 'hides', 'hill', 'house', 'in', 'juice', 'jumps', 'man', 'mat', 'meat', 'milk', 'moon', 'mouse', 'night', 'on', 'over', 'paper', 'park', 'plays', 'reads', 'rises', 'river', 'rock', 'runs', 'school', 'sea', 'seed', 'sets', 'shine', 'shines', 'sings', 'sits', 'sky', 'sleeps', 'stars', 'store', 'sun', 'swims', 'table', 'tea', 'the', 'to', 'tree', 'under', 'walks', 'wall', 'watches', 'water', 'west', 'window', 'with', 'woman', '[MASK]']
{{< /indentedblock >}}
```python
class MiniBert(nn.Module):
    def __init__(self, vocab_size:int, d_model:int):
        super().__init__()
        # 초기화 분산을 줄이기 위해 0.01 또는 0.1을 곱함
        scale = 0.01

        # 1. Token Embedding 테이블
        self.E = nn.Parameter(
            torch.randn(vocab_size, d_model) * scale
        )
        # 주의: E에는 순서가 있으며, word2id의 순서와 같음
        # 나중에 input_ids = [word2id[w] for w in words]를 쓰기 때문

        # 2. Attention 가중치
        self.W_Q = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )
        self.W_K = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )
        self.W_V = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )

        # 3. MLM Head 중간 매핑
        self.W_dense = nn.Parameter(
            torch.randn(d_model, d_model) * scale
        )
        self.b_dense = nn.Parameter(
            torch.zeros(d_model)
        )

        # 4. vocab bias (embedding 가중치 공유)
        self.b_vocab = nn.Parameter(
            torch.zeros(vocab_size)
        )

        self.dropout = nn.Dropout(p=0.1) # BERT 표준은 0.1 (10%)
        self.layer_norm = nn.LayerNorm(d_model)
    
    def bert_forward(self, input_ids):
        X = self.E[input_ids] # Shape: [seq_len, d_model]

        # 2. Q, K, V 계산
        Q = X @ self.W_Q # Shape: [seq_len, d_model]
        K = X @ self.W_K # Shape: [seq_len, d_model]
        V = X @ self.W_V # Shape: [seq_len, d_model]

        # 3. Self Attention 계산
        d_k = Q.shape[-1]
        # transpose(-2, -1) 뒤에서 두 번째 차원과 마지막 차원을 맞바꿈
        # 나중에 torch의 batch를 처리하기 위한 것. 여기서는 본질적으로 Q @ K.T
        scores = Q @ K.transpose(-2, -1)
        # scores = Q @ K.T 
        # Shape: [seq_len, seq_len]
        scaled_scores = scores/torch.sqrt(torch.tensor(d_k)) 
        A = torch.softmax(scaled_scores, dim = -1) # Shape: [seq_len, seq_len]

        Z = A @ V # (seq_len, d_model)

        # Attention 결과에 Dropout 적용
        Z = self.dropout(Z) # 

        # 잔차 연결 + LayerNorm
        # 공식의 본질: Output = Norm(Input + Attention(Input))
        # 기울기가 Input으로 바로 흘러갈 수 있는 "고속도로"가 생김
        Z = self.layer_norm(Z + X) # (seq_len, d_model)

        # 4. Refinement (Dense Layer + Activation)
        # Z_refined = GELU(Z * W + b)
        # Shape: (seq_len, d_model)
        Z_refined = torch.nn.functional.gelu(Z @ self.W_dense + self.b_dense)
        
        # 5. Output Logits (Weight Tying)
        # E의 전치를 재사용해 예측
        # E가 word2id 순서이므로 logits도 word2id 순서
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
            if len(words) < 2: continue # 단어가 두 개 미만이면 건너뜀

            # 1. 단어를 ID로 변환
            input_ids = [word2id[w] for w in words]
            
            # 2. 가릴 위치를 무작위로 선택
            mask_pos = np.random.randint(0, len(words))
            target_word_id = input_ids[mask_pos] # 정답
            
            # 3. 입력의 이 위치를 [MASK]로 교체
            input_ids[mask_pos] = word2id['[MASK]']
            
            # Tensor로 변환해 모델에 입력
            input_tensor = torch.tensor(input_ids) 

            # --- 순전파 ---
            optimizer.zero_grad() # 이전 단계의 기울기 초기화
            
            logits, _ = model.bert_forward(input_tensor)

            # ==========================================
            #   Loss 계산 시작
            # ==========================================

            # 1. 위치 확정: [MASK] 위치의 예측 결과만 필요함
            # mask_logits는 각 단어의 점수를 담은 긴 벡터
            mask_logits = logits[mask_pos] 
            
            # 2. 직접 Softmax 계산: 점수를 확률로 변환 (0.0 ~ 1.0)
            # dim=0은 이 벡터 하나의 내부에서 정규화한다는 뜻
            probs = torch.softmax(mask_logits, dim=0)
            
            # 3. 정답 확정: "정답"에 해당하는 확률을 꺼냄
            # 예: target_word_id가 5이면 인덱스 5의 확률을 확인
            target_prob = probs[target_word_id]
            
            # 4. Loss 계산: -log(확률)
            # cross entropy loss: - sum (y_i * log(p_i))
            # 확률이 1에 가까울수록 log 값은 0에 가까워지고 loss는 작아짐
            # target_prob가 0일 때 log 오류를 막기 위해 아주 작은 값 1e-9를 더함
            loss = -torch.log(target_prob + 1e-9)

            # ==========================================
            #   Loss 계산 끝
            # ==========================================

            # --- 역전파 & 파라미터 업데이트 ---
            loss.backward()  # W_Q, E 등 모든 파라미터의 기울기를 자동으로 계산
            optimizer.step() # param -= lr * grad를 자동으로 실행
            
            total_loss += loss.item()

        if epoch % 50 == 0:
            print(f"Epoch {epoch}, Loss: {total_loss/len(sentences):.4f}")
        
    print("학습 완료!")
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
학습 완료!
{{< /indentedblock >}}
여기에는 짚고 넘어갈 점이 꽤 있습니다. 먼저, 앞의 설명에서는 `$Z_\text{mask}$`만 사용했는데, 학습 코드에서는 `$Z$` 전체를 사용했습니다. 왜 그럴까요?

- GPU는 병렬로 계산하므로, `$Z_\text{mask}$`만 계산하든 `$Z$` 전체를 계산하든 자원 사용량에 큰 차이가 없습니다.
- 실제 BERT 학습에서는 글자 하나만이 아니라 여러 개를 무작위로 가립니다.
- 실제 BERT 학습에서 Self Attention은 한 층이 아니라 예컨대 12층처럼 여러 층입니다. 이때 두 번째 층의 입력은 `$Z_\text{mask}$`가 아니라 `$Z$`입니다.
또한 dropout도 사용했습니다: `Z = self.dropout(Z)`. 이것은 이해하기 쉽습니다. 먼저 `$Z$`의 차원은 `$m \times d$`입니다. Dropout은 각 원소, 즉 각 행(각 글자)의 각 숫자가 10%의 확률로 0이 된다는 뜻입니다(이 확률은 조절할 수 있는 파라미터입니다). 그리고 각 행에서 dropout 전후의 기댓값이 같아야 하므로 나머지 숫자도 바꿔 주어야 합니다. 각 숫자를 `$0.9$`로 나누기만 하면 됩니다. 이것이 이른바 inverted dropout입니다. 왜 이렇게 할까요? 일부 데이터가 없는 상황에서도 모델이 온 힘을 다해 잘 예측하도록 만들기 때문입니다.

`Z = self.layer_norm(Z + X)`도 사용했습니다. 본질은 Output = Norm(Input + Attention(Input))입니다. 이것은 허카이밍(Kaiming He)의 유명한 ResNet 논문의 핵심으로, 모델의 적합 성능을 크게 높여 줍니다.

또 Loss가 대체로 계속 줄어들지만 가끔 오르내리는 것을 볼 수 있습니다. 가리는 단어가 무작위라서 때로는 더 어려운 문제가 나오기 때문에 정상입니다.

이제 몇 문장으로 테스트해 보겠습니다:

- The man eats the MASK
- The man read the MASK
- The man MASK the book

이 문장들은 학습 데이터에 없지만, 단어는 모두 학습 때 본 것들입니다. 모델이 올바른 단어를 예측하는지 보겠습니다.


```python
def predict(model:MiniBert, sentence:str, word2id:Dict, id2word:Dict):
    # --- 1. 준비 ---
    model.eval() # Dropout 끄기

    words = sentence.split()
    try:
        mask_idx = words.index('[MASK]')
    except ValueError:
        print(f"오류: 문장 '{sentence}'에서 [MASK]를 찾을 수 없음")
        return
    
    input_ids = [word2id.get(w,0) for w in words]
    input_tensor = torch.tensor([input_ids]) # Tensor로 변환하고 Batch 차원 추가: [seq_len] -> [1, seq_len]

    # --- 2. 모델 추론 ---
    with torch.no_grad(): # 예측 시에는 기울기가 필요 없어 메모리 절약
        logits, _ = model.bert_forward(input_tensor)
    
    # --- 3. 결과 추출 ---
    # logits 형태: [batch=1, seq_len, vocab_size]
    # [MASK] 위치의 예측 결과만 필요함
    # E가 word2id 순서이므로 logits도 word2id 순서
    mask_logits = logits[0, mask_idx, :] # Shape: (1, 1, vocab_size)

    probs = torch.softmax(mask_logits, dim = -1)

    # 확률이 가장 높은 단어 5개 추출
    top_k = torch.topk(probs, k=5)
    top_ids = top_k.indices.tolist()
    top_values = top_k.values.tolist()

    # --- 4. 결과 출력 ---
    print(f"\n📝 입력 문장: {sentence}")
    print(f"📍 [MASK] 위치: {mask_idx}번째 단어")
    print("🤖 모델 예측 결과:")
    print("-" * 30)
    for i in range(len(top_ids)):
        word = id2word[top_ids[i]]
        score = top_values[i]
        print(f"  {i+1}. {word:<10} (신뢰도: {score:.2%})")
    print("-" * 30)
```


```python
# 테스트 1: 목적어 (Object)
# 예상: eats 뒤에는 음식이 와야 함 (apple, fish, meat)
predict(trained_model, "the man eats the [MASK]", word2id, id2word)
```

{{< indentedblock >}}
📝 입력 문장: the man eats the [MASK]
📍 [MASK] 위치: 4번째 단어
🤖 모델 예측 결과:
------------------------------
1. meat       (신뢰도: 99.51%)
2. ball       (신뢰도: 0.31%)
3. woman      (신뢰도: 0.06%)
4. bread      (신뢰도: 0.05%)
5. fish       (신뢰도: 0.02%)
------------------------------
{{< /indentedblock >}}
```python
# 테스트 2: 
predict(trained_model, "the man read the [MASK]", word2id, id2word)
```

{{< indentedblock >}}
📝 입력 문장: the man read the [MASK]
📍 [MASK] 위치: 4번째 단어
🤖 모델 예측 결과:
------------------------------
1. book       (신뢰도: 47.85%)
2. meat       (신뢰도: 20.08%)
3. house      (신뢰도: 11.64%)
4. store      (신뢰도: 7.70%)
5. bread      (신뢰도: 3.66%)
------------------------------
{{< /indentedblock >}}
```python
# 테스트 3: 동사 (Verb) / 문법
# 예상: man과 book 사이에는 동작이 와야 함 (reads, likes, buys, sees)
predict(trained_model, "the man [MASK] the book", word2id, id2word)
```

{{< indentedblock >}}
📝 입력 문장: the man [MASK] the book
📍 [MASK] 위치: 2번째 단어
🤖 모델 예측 결과:
------------------------------
1. man        (신뢰도: 71.53%)
2. plays      (신뢰도: 22.49%)
3. woman      (신뢰도: 5.23%)
4. over       (신뢰도: 0.59%)
5. cat        (신뢰도: 0.08%)
------------------------------
{{< /indentedblock >}}
앞의 두 개는 괜찮지만 세 번째는 그저 그렇습니다.

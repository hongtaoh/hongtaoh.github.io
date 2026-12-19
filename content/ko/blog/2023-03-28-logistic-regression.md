---

title: "로지스틱 회귀 설명"
date: 2023-04-24
author: Hongtao Hao
slug: lr
draft: false
toc: true
tags: ML

---

*이 글은 [중국어 원문](/cn/2023/04/24/lr/)을 AI로 번역한 것입니다.*



```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from collections import Counter
import random
```

## 데이터 소개

MNIST 데이터에 대한 자세한 소개는 [여기](/en/2022/09/26/knn/#introduction-to-mnist-dataset)를 참고하세요(영어)


```python
file = '../static/files/large/mnist_train.csv'
```


```python
df = pd.read_csv(file)
```


```python
df.shape
```




{{< indentedblock >}}
(59999, 785)
{{< /indentedblock >}}
```python
df.head(2)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>5</th>
      <th>0</th>
      <th>0.1</th>
      <th>0.2</th>
      <th>0.3</th>
      <th>0.4</th>
      <th>0.5</th>
      <th>0.6</th>
      <th>0.7</th>
      <th>0.8</th>
      <th>...</th>
      <th>0.608</th>
      <th>0.609</th>
      <th>0.610</th>
      <th>0.611</th>
      <th>0.612</th>
      <th>0.613</th>
      <th>0.614</th>
      <th>0.615</th>
      <th>0.616</th>
      <th>0.617</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>...</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>4</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>...</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
<p>2 rows × 785 columns</p>
</div>




```python
df.iloc[1,:].max()
```




{{< indentedblock >}}
255
{{< /indentedblock >}}
```python
def data_loader(file):
    df = pd.read_csv(file)
    x = (df.iloc[:, 1:]/255.0).to_numpy()
    y = df.iloc[:, 0].to_numpy()
    return (x, y)
```


```python
x_train, y_train = data_loader(file)
```


```python
x_train
```




{{< indentedblock >}}
array([[0., 0., 0., ..., 0., 0., 0.],
[0., 0., 0., ..., 0., 0., 0.],
[0., 0., 0., ..., 0., 0., 0.],
...,
[0., 0., 0., ..., 0., 0., 0.],
[0., 0., 0., ..., 0., 0., 0.],
[0., 0., 0., ..., 0., 0., 0.]])
{{< /indentedblock >}}
```python
y_train
```




{{< indentedblock >}}
array([0, 4, 1, ..., 5, 6, 8])
{{< /indentedblock >}}
```python
example_to_draw = x_train[0, :].reshape(28,28)
plt.imshow(example_to_draw, cmap='gray')
plt.show()
```


![png](/cn/blog/2023-03-28-logistic-regression_files/2023-03-28-logistic-regression_12_0.png)


```python
test_labels = [8, 4]
indices = np.where(np.isin(y_train, test_labels))[0]

x = x_train[indices]
y = y_train[indices]

# 숫자가 8이면 0으로 바꿈
y[y == test_labels[0]] = 0

# 숫자가 4이면 1로 바꿈
y[y == test_labels[1]] = 1
```

## 로지스틱 회귀의 원리

무엇을 하려는지 먼저 살펴보겠습니다. `x`는 학습 데이터이고 `y`는 우리가 원하는 결과입니다. 아무 예나 하나 보겠습니다:


```python
x.shape, y.shape

# 예시는 총 11693개. x의 각 행은 숫자 하나.
```




{{< indentedblock >}}
((11693, 784), (11693,))
{{< /indentedblock >}}
```python
example_to_draw = x[345, :].reshape(28,28)
plt.imshow(example_to_draw, cmap='gray')
plt.show()

# 이것은 8
```


![png](/cn/blog/2023-03-28-logistic-regression_files/2023-03-28-logistic-regression_16_0.png)


이제 하고 싶은 일은 이렇습니다. 숫자 하나, 즉 x의 아무 행이나 하나 주면, 그것이 어떤 숫자인지 알려 주는 것입니다. 사람 눈으로는 쉽지만, 이제는 기계가 숫자를 알아보게 해야 합니다.

잘 보세요. x의 각 행은 784개의 픽셀이고, 각 픽셀은 0과 1 사이의 값입니다. 값이 낮을수록 색이 어둡습니다. 위 그림의 흰 부분은 값이 높아 1.0에 가까울 것입니다.

대략 이런 모습입니다:

![](/cn/blog/2023-03-28-logistic-regression_files/lr1.png)

숫자를 255로 나누면 우리가 원하는 형태가 됩니다(차원은 다르지만).

위 그림의 [출처](https://observablehq.com/d/01f7c541e3f547f2)


```python
# x[0, :]
```

자연스러운 생각은 픽셀마다 가중치를 주는 것입니다. 지금 구분하려는 숫자는 8과 4입니다. 숫자가 8이면 최종 계산 결과가 0이 되고, 4이면 1이 되기를 바랍니다.

여러분이 기계라면 어떻게 하시겠습니까? 4를 쓸 때는 왼쪽에 세로획을 긋고 오른쪽 가까이에 또 세로획을 긋습니다. 그렇다면 그 픽셀들에 큰 가중치를 주어 계산 결과가 커지게 할 수 있습니다(뒤에서 설명하겠지만 이 값을 변환하는데, 값이 클수록 변환 결과가 1에 가까워집니다). 8을 쓸 때는 가운데 위쪽과 가운데 아래쪽에 각각 곡선을 그립니다. 그렇다면 그 픽셀들에는 작은 가중치를 주어 계산 결과가 작아지게, 즉 0에 가까워지게 할 수 있습니다.

정리해 보겠습니다. 맞혀야 할 각 숫자, 즉 x의 한 행에는 784개의 수가 있습니다. 각 수에 가중치를 주고 이를 w라고 합니다. w는 `$784 \times 1$` 벡터입니다. w 외에 숫자가 하나 더 필요한데, 바로 '편향'(bias)입니다. 편향은 밸브처럼 가중 계산 결과를 미세하게 조정합니다. 우리의 목표는 충치 없는 치아! (중국의 유명한 치약 광고 문구입니다.) 농담이고, 우리의 목표는 x의 각 행(즉, 각 이미지)에 대해 가중치와 편향을 적용한 결과 `$x_i w + b$`가 그 행이 나타내는 숫자와 정확히 같아지는 w와 b를 찾는 것입니다. 다시 말해 결과가 0 아니면 1이 되게 해야 합니다.

그런데 문제는 `$x_i w + b$`가 반드시 0과 1 사이에 있지는 않다는 것입니다. 정확히 0이나 1이 되는 것은 말할 것도 없습니다. 어떻게 할까요?

이제 로지스틱 회귀가 등장할 차례입니다.

예를 들어 보겠습니다. `$w$`는 `$784 \times 1$` 벡터이고 `$b$`는 숫자 하나입니다. 임의의 값으로 초기화해 보겠습니다:


```python
m = x.shape[1]

w = np.random.rand(m)
b = np.random.rand()
```


```python
def check_random_pred_result(n):
    """0과 len(x) - 1 사이의 정수 n개를 무작위로 뽑아, 실제 결과와 w, b에 따른 예측 결과를 비교
    """
    rand_idxs = random.sample(range(0, len(x)), n)
    for i in rand_idxs:
        h = x[i, :]@w + b
        a = str(1/(1+np.exp(-h)))
        result = str(y[i])
        print("Actual result is "+ result + ", prediction is " + a)
```


```python
check_random_pred_result(10)
```

{{< indentedblock >}}
Actual result is 0, prediction is 1.0
Actual result is 1, prediction is 1.0
Actual result is 1, prediction is 1.0
Actual result is 0, prediction is 1.0
Actual result is 1, prediction is 1.0
Actual result is 0, prediction is 1.0
Actual result is 1, prediction is 1.0
Actual result is 0, prediction is 1.0
Actual result is 0, prediction is 0.9999999999998657
Actual result is 0, prediction is 1.0
{{< /indentedblock >}}
```python
np.log(0.1)
```




{{< indentedblock >}}
-2.3025850929940455
{{< /indentedblock >}}
예측이 항상 1인 것을 볼 수 있습니다. 위의 무작위 파라미터 w, b로는 목표를 이룰 수 없다는 뜻입니다. 실제 결과와 예측 결과를 바탕으로 파라미터를 한 단계씩 조정해, 예측이 실제 결과에 가까워지게 해야 합니다. 다음 핵심 질문은 파라미터를 어떻게 조정하느냐입니다.

먼저 실제 결과와 예측 결과의 오차를 봐야 합니다. 가장 단순한 측정 방법은 둘을 빼는 것이지만, 이 방법은 머신러닝에 적합하지 않습니다. 그 이유는 아직 설명할 수 없습니다. 보통 쓰는 측정 방법, 즉 흔히 말하는 '손실 함수'(loss function)는 binary cross entropy입니다. 실제 결과를 `$y$`, 예측 결과를 `$a$`라고 하고, 둘의 차이를 binary cross entropy loss로 측정합니다.

`$$L = - (y \cdot log(a) + (1-y)\cdot log(1-a))$$`

예를 들어 실제 결과가 `$ y = 0$`이고 예측이 `$a = 1$`일 때 손실은 다음과 같습니다:

`$$L = - (0 \cdot log(1) - 1 \cdot log(0.001))$$`

`$log(0)$`은 정의되지 않으므로 `$log(0.001)$`을 계산했다는 점에 유의하세요. 물론 `$log(0.1)$`, `$log(0.01)$` 등을 써도 괜찮습니다.

cross entropy loss에 대한 자세한 내용은 [여기](https://towardsdatascience.com/cross-entropy-loss-function-f38c4ec8643e)를 참고하세요. entropy에 대해서는 제가 쓴 [입문 글](/en/2022/09/21/entropy/)(영어)을 보세요.

손실 계산 자체가 목적은 아닙니다. 목적은 파라미터 `$w$`와 `$b$`를 조정해 계산할 때마다 손실이 줄어들게, 즉 예측 결과가 실제 결과에 가까워지게 하는 것입니다. 결국 손실 함수를 최소화하려는 것입니다. 전형적인 최적화 문제이며, `$L$`을 미분해야 합니다.

`$L$`을 미분하기 위해, 먼저 `$a$`를 어떻게 계산했는지 떠올려 보겠습니다. 위의 `check_random_pred_result` 함수에서 다음을 알 수 있습니다:

`$$a = \frac{1}{1 + e^{-h}}$$`

`$$h = w^T \cdot x + b$$`

여기서 `$x$`는 숫자 하나의 이미지, 즉 `$784 \times 1$` 행렬입니다.

연쇄 법칙(chain rule)에 따라 다음을 알 수 있습니다:

`$$\frac{\partial L}{\partial w} = \frac{\partial L}{\partial a} \cdot \frac{\partial a}{\partial h} \cdot \frac{\partial h}{\partial w}$$`

미적분 규칙에 따라 다음을 알 수 있습니다:

`$$\frac{\partial L}{\partial a} = \frac{a - y}{a (1-a)}$$`

(왜 그런지 모르겠다면 [여기](/en/2022/11/28/log-derivative/)를 보세요(영어).)

`$$\frac{\partial a}{\partial h} = a(1-a)$$`

(왜 그런지 모르겠다면 [여기](/en/2022/10/30/sigmoid-derivative/)를 보세요(영어).)

`$$\frac{\partial h}{\partial w} = x$$`

따라서

`$$\frac{\partial L}{\partial w} = x(a-y)$$`

위 계산 과정은 [Giang의 글](https://math.stackexchange.com/a/3220477)을 참고했습니다.

미적분을 배웠다면 함수 `$L(w)$` 위의 모든 점에서 기울기가 `$x(a-y)$`라는 것을 알 것입니다. `$L(w)$`를 최소화하려면 기울기가 0이 되어야 합니다. 기울기 `$x(a-y)$`의 **반대** 방향으로 움직이면 됩니다.

![](https://editor.analyticsvidhya.com/uploads/2260058912gradient%20decent.jpg)

위 그림의 [출처](https://editor.analyticsvidhya.com/uploads/2260058912gradient%20decent.jpg)


이 방향으로 움직일 때 내딛는 걸음의 크기를 `$\alpha$`라고 합니다.

`$\frac{\partial L}{\partial w}$`는 구했지만 `$\frac{\partial L}{\partial b}$`는 아직 구하지 않았습니다:

마찬가지로 연쇄 법칙에 따라 다음을 알 수 있습니다:

`$$\frac{\partial L}{\partial b} = \frac{\partial L}{\partial a} \cdot \frac{\partial a}{\partial h} \cdot \frac{\partial h}{\partial b}$$`

왜냐하면

`$$\frac{\partial h}{\partial b} = 1$$`

따라서

`$$\frac{\partial L}{\partial b} = a-y$$`

## 로지스틱 회귀 코드 구현


```python
epochs = 20
alpha = 0.001
loss_prev = 10e6

w = np.random.rand(m)
b = np.random.rand()

for epoch in range(epochs):
    # x: n * 784, w: 784 * 1, b: 1
    # h: n * 1
    a = x@w + b
    
    # a: n * 1
    a = 1/(1+np.exp(-a))
    
    # log(0)이 되는 경우를 방지
    a = np.clip(a, .001, .999)
    
    # y: n * 1, a - y: n * 1, x.T: 784 * n
    # w: 784 * 1
    w -= alpha * (x.T)@(a-y)
    
    # 전체 데이터에 대한 b의 경사 하강
    b -= alpha * np.sum(a - y)
    
    loss = - np.sum(y*np.log(a) + (1-y)*np.log(1-a))
    loss_reduction = loss_prev - loss
    loss_prev = loss
    
    accuracy = sum((a > 0.5).astype(int) == y)/len(y)
    
    print('에포크', epoch+1, ' 손실 {:.7}'.format(loss), \
          ' 손실 감소량 {:.7}'.format(loss_reduction), \
          ' 정확도 {:.4%}'.format(accuracy)
         )
```

{{< indentedblock >}}
에포크 1  손실 40423.12  손실 감소량 9.959577e+06  정확도 49.9615%
에포크 2  손실 40360.96  손실 감소량 62.16079  정확도 50.0385%
에포크 3  손실 4768.256  손실 감소량 35592.7  정확도 92.9958%
에포크 4  손실 3987.25  손실 감소량 781.0061  정확도 94.1760%
에포크 5  손실 2917.86  손실 감소량 1069.39  정확도 95.6555%
에포크 6  손실 2574.908  손실 감소량 342.9524  정확도 96.0746%
에포크 7  손실 2240.881  손실 감소량 334.0268  정확도 96.5107%
에포크 8  손실 2018.176  손실 감소량 222.7048  정확도 96.8015%
에포크 9  손실 1832.603  손실 감소량 185.573  정확도 97.0837%
에포크 10  손실 1690.942  손실 감소량 141.6609  정확도 97.3830%
에포크 11  손실 1576.743  손실 감소량 114.1989  정확도 97.4942%
에포크 12  손실 1484.596  손실 감소량 92.14695  정확도 97.6311%
에포크 13  손실 1404.526  손실 감소량 80.07013  정확도 97.7337%
에포크 14  손실 1334.377  손실 감소량 70.14969  정확도 97.8620%
에포크 15  손실 1272.573  손실 감소량 61.80361  정확도 97.9560%
에포크 16  손실 1215.019  손실 감소량 57.55356  정확도 98.0074%
에포크 17  손실 1163.796  손실 감소량 51.2235  정확도 98.1271%
에포크 18  손실 1119.302  손실 감소량 44.49405  정확도 98.2126%
에포크 19  손실 1080.866  손실 감소량 38.4359  정확도 98.3067%
에포크 20  손실 1045.379  손실 감소량 35.48718  정확도 98.3323%
{{< /indentedblock >}}
## 테스트


```python
x_test, y_test = data_loader('../static/files/large/mnist_test.csv')
test_labels = [8, 4]
indices = np.where(np.isin(y_test, test_labels))[0]

x = x_test[indices]
y = y_test[indices]

# 숫자가 8이면 0으로 바꿈
y[y == test_labels[0]] = 0

# 숫자가 4이면 1로 바꿈
y[y == test_labels[1]] = 1
```


```python
h = x@w + b
a = 1/(1+np.exp(-h))
accuracy = sum((a > 0.5).astype(int) == y)/len(y)
print(' 정확도 {:.4%}'.format(accuracy))
```

{{< indentedblock >}}
정확도 98.6708%
{{< /indentedblock >}}
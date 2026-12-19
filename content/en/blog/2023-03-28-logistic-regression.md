---

title: "Logistic Regression Explained"
date: 2023-04-24
author: Hongtao Hao
slug: lr
draft: false
toc: true
tags: ML

---

*This post was translated with AI from the [Chinese original](/cn/2023/04/24/lr/).*



```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from collections import Counter
import random
```

## About the Data

For more about the MNIST data, see [here](/en/2022/09/26/knn/#introduction-to-mnist-dataset)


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

# If the digit is 8, we turn it into 0
y[y == test_labels[0]] = 0

# If the digit is 4, we turn it into 1
y[y == test_labels[1]] = 1
```

## How Logistic Regression Works

Let's look at what we want to do. `x` is the training data, and `y` is the result we want. Let's look at a random example:


```python
x.shape, y.shape

# We have 11693 examples in total. Each row of x is a digit.
```




{{< indentedblock >}}
((11693, 784), (11693,))
{{< /indentedblock >}}
```python
example_to_draw = x[345, :].reshape(28,28)
plt.imshow(example_to_draw, cmap='gray')
plt.show()

# This is an 8
```


![png](/cn/blog/2023-03-28-logistic-regression_files/2023-03-28-logistic-regression_16_0.png)


What we want to do now is this: I give you a digit, that is, any row of x, and you tell me which digit it is. That's easy for human eyes, but now we need a machine to do it.

Look closely. Each row of x is 784 pixels, and each pixel is a value between 0 and 1. The lower the value, the darker the color. The white parts in the image above must have high values, close to 1.0.

It looks roughly like this:

![](/cn/blog/2023-03-28-logistic-regression_files/lr1.png)

Dividing the numbers by 255 gives what we want (although the dimensions differ).

[Source](https://observablehq.com/d/01f7c541e3f547f2) of the image above


```python
# x[0, :]
```

A natural idea is to give every pixel a weight. We want to distinguish 8 and 4. When the digit is 8, we want the final result to be 0. When it's 4, we want the result to be 1.

So if you were the machine, what would you do? When we write a 4, we draw a vertical stroke on the left and another toward the right. So we could give those pixels larger weights, which makes the result larger (as we'll see later, we transform the value, and the larger it is, the closer the transformed result is to 1). When we write an 8, we draw a curve in the upper middle and another in the lower middle. So we could give those pixels smaller weights, which makes the result smaller, that is, closer to 0.

To summarize: each digit we want to guess, that is, each row of x, has 784 numbers. We give each number a weight, which we call w. w is a `$784 \times 1$` vector. Besides w, we need one more number, the bias, which works like a valve that fine-tunes the weighted result. Our goal is: no cavities! (A classic Chinese toothpaste ad.) Just kidding. Our goal is to find w and b such that for each row of x (that is, each image), the result after weighting and adjusting for bias, `$x_i w + b$`, is exactly the digit shown in that row. In other words, we want the result to be either 0 or 1.

The problem, however, is that `$x_i w + b$` isn't necessarily between 0 and 1, let alone exactly 0 or 1. What do we do?

Enter logistic regression.

Let's work through an example. We know that `$w$` is a `$784 \times 1$` vector and `$b$` is a number. Let's initialize them with random values:


```python
m = x.shape[1]

w = np.random.rand(m)
b = np.random.rand()
```


```python
def check_random_pred_result(n):
    """Randomly draw n integers between 0 and len(x) - 1, and compare the true results with the predictions based on w, b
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
The prediction is always 1, which means the random parameters w and b above can't do the job. What we need to do is adjust the parameters step by step, based on the true and predicted results, until our predictions approach the true results. The next key question is how to adjust them.

First, we need to look at the error between the true and predicted results. The crudest way to measure it is to subtract one from the other, but that isn't suitable for machine learning. I can't explain why just yet. The measure we usually use, commonly called the loss function, is binary cross entropy. Let the true result be `$y$` and the prediction be `$a$`. We measure the difference between them with binary cross entropy loss.

`$$L = - (y \cdot log(a) + (1-y)\cdot log(1-a))$$`

For example, when the true result is `$ y = 0$` and the prediction is `$a = 1$`, the loss is:

`$$L = - (0 \cdot log(1) - 1 \cdot log(0.001))$$`

Note that `$log(0)$` is undefined, so we compute `$log(0.001)$`. Of course, `$log(0.1)$`, `$log(0.01)$`, and so on would be fine too.

For more on cross entropy loss, see [here](https://towardsdatascience.com/cross-entropy-loss-function-f38c4ec8643e). For entropy, see [an introduction I wrote](/en/2022/09/21/entropy/).

Computing the loss isn't the goal in itself. The goal is to adjust `$w$` and `$b$` so that the loss gets smaller each time, that is, so that the predictions approach the true results. So what we ultimately want is to minimize the loss. This is a classic optimization problem. We need to differentiate `$L$`.

To differentiate `$L$`, let's first recall how `$a$` is computed. From the function `check_random_pred_result` above, we know:

`$$a = \frac{1}{1 + e^{-h}}$$`

`$$h = w^T \cdot x + b$$`

where `$x$` is the image of one digit, that is, a `$784 \times 1$` matrix.

By the chain rule, we know:

`$$\frac{\partial L}{\partial w} = \frac{\partial L}{\partial a} \cdot \frac{\partial a}{\partial h} \cdot \frac{\partial h}{\partial w}$$`

From the rules of calculus, we know:

`$$\frac{\partial L}{\partial a} = \frac{a - y}{a (1-a)}$$`

(If you don't know why, see [here](/en/2022/11/28/log-derivative/).)

`$$\frac{\partial a}{\partial h} = a(1-a)$$`

(If you don't know why, see [here](/en/2022/10/30/sigmoid-derivative/).)

`$$\frac{\partial h}{\partial w} = x$$`

Therefore,

`$$\frac{\partial L}{\partial w} = x(a-y)$$`

The derivation above is based on [a post by Giang](https://math.stackexchange.com/a/3220477).

If you've studied calculus, you'll know that the slope at every point of the function `$L(w)$` is `$x(a-y)$`. We want to minimize `$L(w)$`, which means we want the slope to become zero. All we need to do is move in the direction **opposite** to the slope `$x(a-y)$`.

![](https://editor.analyticsvidhya.com/uploads/2260058912gradient%20decent.jpg)

[Source](https://editor.analyticsvidhya.com/uploads/2260058912gradient%20decent.jpg) of the image above


The size of the step we take in this direction is called `$\alpha$`.

We've computed `$\frac{\partial L}{\partial w}$`, but not yet `$\frac{\partial L}{\partial b}$`:

Again by the chain rule, we know:

`$$\frac{\partial L}{\partial b} = \frac{\partial L}{\partial a} \cdot \frac{\partial a}{\partial h} \cdot \frac{\partial h}{\partial b}$$`

Because

`$$\frac{\partial h}{\partial b} = 1$$`

Therefore

`$$\frac{\partial L}{\partial b} = a-y$$`

## Logistic Regression in Code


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
    
    # Avoid log(0)
    a = np.clip(a, .001, .999)
    
    # y: n * 1, a - y: n * 1, x.T: 784 * n
    # w: 784 * 1
    w -= alpha * (x.T)@(a-y)
    
    # Gradient descent on b over all the data
    b -= alpha * np.sum(a - y)
    
    loss = - np.sum(y*np.log(a) + (1-y)*np.log(1-a))
    loss_reduction = loss_prev - loss
    loss_prev = loss
    
    accuracy = sum((a > 0.5).astype(int) == y)/len(y)
    
    print('Epoch', epoch+1, ' loss {:.7}'.format(loss), \
          ' loss reduced by {:.7}'.format(loss_reduction), \
          ' accuracy {:.4%}'.format(accuracy)
         )
```

{{< indentedblock >}}
Epoch 1  loss 40423.12  loss reduced by 9.959577e+06  accuracy 49.9615%
Epoch 2  loss 40360.96  loss reduced by 62.16079  accuracy 50.0385%
Epoch 3  loss 4768.256  loss reduced by 35592.7  accuracy 92.9958%
Epoch 4  loss 3987.25  loss reduced by 781.0061  accuracy 94.1760%
Epoch 5  loss 2917.86  loss reduced by 1069.39  accuracy 95.6555%
Epoch 6  loss 2574.908  loss reduced by 342.9524  accuracy 96.0746%
Epoch 7  loss 2240.881  loss reduced by 334.0268  accuracy 96.5107%
Epoch 8  loss 2018.176  loss reduced by 222.7048  accuracy 96.8015%
Epoch 9  loss 1832.603  loss reduced by 185.573  accuracy 97.0837%
Epoch 10  loss 1690.942  loss reduced by 141.6609  accuracy 97.3830%
Epoch 11  loss 1576.743  loss reduced by 114.1989  accuracy 97.4942%
Epoch 12  loss 1484.596  loss reduced by 92.14695  accuracy 97.6311%
Epoch 13  loss 1404.526  loss reduced by 80.07013  accuracy 97.7337%
Epoch 14  loss 1334.377  loss reduced by 70.14969  accuracy 97.8620%
Epoch 15  loss 1272.573  loss reduced by 61.80361  accuracy 97.9560%
Epoch 16  loss 1215.019  loss reduced by 57.55356  accuracy 98.0074%
Epoch 17  loss 1163.796  loss reduced by 51.2235  accuracy 98.1271%
Epoch 18  loss 1119.302  loss reduced by 44.49405  accuracy 98.2126%
Epoch 19  loss 1080.866  loss reduced by 38.4359  accuracy 98.3067%
Epoch 20  loss 1045.379  loss reduced by 35.48718  accuracy 98.3323%
{{< /indentedblock >}}
## Testing


```python
x_test, y_test = data_loader('../static/files/large/mnist_test.csv')
test_labels = [8, 4]
indices = np.where(np.isin(y_test, test_labels))[0]

x = x_test[indices]
y = y_test[indices]

# If the digit is 8, we turn it into 0
y[y == test_labels[0]] = 0

# If the digit is 4, we turn it into 1
y[y == test_labels[1]] = 1
```


```python
h = x@w + b
a = 1/(1+np.exp(-h))
accuracy = sum((a > 0.5).astype(int) == y)/len(y)
print(' accuracy {:.4%}'.format(accuracy))
```

{{< indentedblock >}}
accuracy 98.6708%
{{< /indentedblock >}}
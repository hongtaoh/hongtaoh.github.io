---

title: 쉽게 배우는 미적분 입문
date: 2023-02-26
author: Hongtao Hao
slug: calculus
draft: false
toc: true
tags: Math

---

*이 글은 [중국어 원문](/cn/2023/02/26/calculus/)을 AI로 번역한 것입니다.*


{{<block class = "note">}}
이 글에서는 [Julia](https://julialang.org/)를 사용합니다.
{{<end>}}


```julia
using Plots
```

## 미분

다음과 같은 상황을 가정해 봅시다. 가로축은 시간이고, 세로축은 자동차 한 대가 t = 0부터 이동한 거리입니다. 예를 들어 t = 2일 때 이동 거리는 약 6.5이고, t = 5일 때는 약 21.5입니다.


```julia
g(x) = - 1/3 * x^3 + 2.5x^2 

plot(g, 0, 5,
    label="",
    xlabel = "Time (s)",
    ylabel = "Distance (m)",
    linewidth=3
)

savefig("/cn/blog/2023-02-26-intro-to-calculus_files/calculus-01.png")
```

![](/cn/blog/2023-02-26-intro-to-calculus_files/calculus-01.png)

*그림 1*

이제 각 시점에서 이 자동차의 속도가 얼마인지 묻는다면 어떻게 구하시겠습니까? 예를 들어 t = 2일 때의 속도 말입니다.

보통 '속도'라고 하면 1초에 몇 미터를 가는지로 이해합니다. 하지만 속도를 살펴볼 때는 1초라는 시간에 한정된 것이 아니라 아주 짧은 순간을 본다는 점에 유의해야 합니다. 예를 들어 쌩쌩 달리는 차를 가리키며 "저 차 정말 빠르다"라고 말할 때, 이는 우리가 본 그 순간의 속도가 빠르다는 뜻이지, 보기 시작한 때부터 1초 동안 빠를 것이라는 뜻이 아닙니다(그 차가 다음 1초 동안 어떻게 될지는 알 수 없습니다). 이것을 이해하면 속도가 아주 짧은 시간 구간에 대한 것임을 알 수 있습니다.

t = 2일 때의 속도로 돌아가 보겠습니다. 이렇게 생각할 수 있습니다. 2초에 아주아주 작은 시간 `$\Delta t$`를 더합니다. 위에서 본 시간에 대한 거리의 식을 `$s(t)$`로 나타내겠습니다:

`$$s(t) = - \frac{1}{3} x^{3} + \frac{5}{2} x^2 $$`

그러면 2초일 때 자동차의 속도는 다음과 같습니다:

`$$\begin{aligned} 
    v(t = 2) &
    = \frac{s(2 + \Delta t) - s(2)}{\Delta t} \\ &
    =  \frac{- \frac{1}{3} (2 + \Delta t)^{3} + \frac{5}{2} (2 + \Delta t)^2 + \frac{1}{3} 2^{3} - \frac{5}{2} 2^2}{\Delta t}\\ &
    = \frac{-\frac{1}{3}\Delta t^3 +6 \Delta t + \frac{1}{2} \Delta t^2}{\Delta t} \\ &
    = -\frac{1}{3}\Delta t^2 + \frac{1}{2} \Delta t + 6
\end{aligned}$$`

**`$\Delta t$`는 아주아주 작으므로 `$-\frac{1}{3}\Delta t^2 + \frac{1}{2} \Delta t$`를 무시할 수 있습니다. 따라서 `$v(t = 2) = 6$`입니다**. `$x = 0.01$`을 대입해 확인해 보겠습니다:


```julia
(g(2 + 0.01) - g(2))/0.01
```




    6.004966666666434



좀 더 일반적으로, 앞의 문제로 돌아가서 이 자동차의 `$x$`초일 때 속도는 얼마일까요?

`$$\begin{aligned} 
    v(t = x) &
    = \frac{s(x + \Delta t) - s(x)}{\Delta t} \\ &
    =  \frac{- \frac{1}{3} (x + \Delta t)^{3} + \frac{5}{2} (x + \Delta t)^2 + \frac{1}{3} x^{3} - \frac{5}{2} x^2}{\Delta t}\\ &
    = \frac{- x^2\Delta t - x \Delta t^2 - \frac{1}{3}\Delta t^3 + 5x \Delta t + \frac{5}{2} \Delta t^2}{\Delta t} \\ &
    = - x^2 - x \Delta t - \frac{1}{3} \Delta t^2 + 5x + \frac{2}{5} \Delta t
\end{aligned}$$`

`$\Delta t$`는 아주 작아 무시할 수 있으므로 위 식은 `$- x^2 + 5x$`로 간단해집니다. 이것이 바로 `$s(t) = - \frac{1}{3} x^{3} + \frac{5}{2} x^2 $`의 **도함수**이며, 다음과 같이 쓸 수 있습니다

`$$s^\prime(x) = - x^2 + 5x$$`

즉:


```julia
f(x) = - x^2 + 5x

plot(f, 0, 5,
    label="",
    xlabel="Time (in seconds)",
    ylabel="Speed ",
    linewidth=3
)

savefig("/cn/blog/2023-02-26-intro-to-calculus_files/calculus-02.png")
```

![](/cn/blog/2023-02-26-intro-to-calculus_files/calculus-02.png)

*그림 2*

`$x =2$`를 대입하면 `$s^\prime(2) = - 2^2 + 5\cdot 2 = 6$`을 얻습니다. 위의 결과와 같습니다.

## 적분

{{<block class = "note">}}
참고: 아래 그림은 모두 3blue1brown의 미적분 입문 영상을 캡처한 것입니다!
{{<end>}}

미분을 다루었으니 이제 적분을 보겠습니다. 위의 그림, 즉 속도 그래프를 예로 들겠습니다. 이번에는 시간에 대한 자동차의 이동 거리 식은 모르고, 시간에 대한 속도의 식만 다음과 같이 안다고 가정합시다

`$$f(x) = x (5 - x)$$`

이것만으로 시간에 대한 자동차의 이동 거리 식 `$g(x)$`가 무엇인지 말할 수 있을까요?

이것은 어려우니, 시간에 대한 자동차의 속도가 다음과 같다고 상상해 봅시다:

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_11.png)

그러면 거리를 계산하는 방법은 쉽게 이해할 수 있습니다. 시간에 속도를 곱해 모두 더하면 됩니다

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_12.png)

위의 각 시간 구간이 점점 더 짧아지면 다음과 같은 결과가 됩니다

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_13.png)

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_14.png)

위 내용을 이해했다면, 어떤 시점, 예컨대 `$t = 2$`까지 자동차가 이동한 거리는 그림 2에서 `$t=0$`부터 `$t=2$`까지의 넓이라는 것을 알 수 있습니다.

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_15.png)

위 그림과 같습니다. `$s(T)$`로 거리와 시간의 관계를 나타내겠습니다. 아주 작은 시간 `$dT$` 동안 거리가 `$ds$`만큼 늘어난다고 합시다. `$ds$`는 강조 표시된 작은 직사각형의 넓이에 해당합니다. `$dT$`가 아주 작을 때 이 넓이는 `$dT * v(T)$`로 근사할 수 있습니다. 따라서 다음과 같습니다:

`$$\frac{ds}{dT} = v(T)$$`

미분의 정의에 따라 `$v(T)$`는 `$s(T)$`의 도함수입니다. 그렇다면 어떤 함수의 도함수가 `$f(x) = -x^2 + 5x$`일까요? 다음과 같을 것입니다

`$$g(x) = -\frac{1}{3}x^3 + \frac{5}{2}x^2 + c$$`

여기서 `$c$`는 상수입니다. `$g(0) = 0$`이므로(시간이 0일 때 이동한 거리는 0입니다) `$c = 0$`입니다. 따라서

`$$g(x) = -\frac{1}{3}x^3 + \frac{5}{2}x^2$$`

이것이 무슨 의미가 있을까요? 의미가 아주 큽니다. 관점을 바꿔 봅시다. 처음부터 그림 2의 함수에서 `$f(0)$`부터 `$f(x)$`까지의 넓이가 `$x$`와 어떤 함수 관계인지, 예를 들어 `$f(0)$`부터 `$f(4)$`까지의 넓이가 얼마인지 물었다면 어떻게 풀어야 할지 전혀 몰랐을 것입니다. 하지만 적분을 이해하고 나면, 그 넓이와 독립 변수의 관계가 바로 그 함수의 적분이라는 것을 알게 됩니다. 그러면 쉽게 풀 수 있습니다.

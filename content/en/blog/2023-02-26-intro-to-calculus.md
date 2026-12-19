---

title: A Gentle Introduction to Calculus
date: 2023-02-26
author: Hongtao Hao
slug: calculus
draft: false
toc: true
tags: Math

---

*This post was translated with AI from the [Chinese original](/cn/2023/02/26/calculus/).*


{{<block class = "note">}}
This post uses [Julia](https://julialang.org/).
{{<end>}}


```julia
using Plots
```

## Differentiation

Consider the following situation. The horizontal axis is time, and the vertical axis is the distance a car has traveled since t = 0. For example, at t = 2 the distance is about 6.5, and at t = 5 it's about 21.5.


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

*Figure 1*

If I asked you for the car's speed at each point in time, how would you work it out? For example, the speed at t = 2.

We usually interpret "speed" as how many meters are covered in one second. But note that when we look at speed, we aren't confined to a full second; we're looking at a very small moment in time. For example, we might point at a car racing by and say, "That car is going so fast." We mean that its speed is high at the instant we look at it, not that it will be fast for the whole second after we start looking (we don't know what it will do in the next second). Once you understand this, you'll see that speed is about a very small interval of time.

Back to the speed at t = 2. We can look at it this way: add a tiny, really tiny, amount of time to 2 seconds, `$\Delta t$`. We write the equation above for distance as a function of time as `$s(t)$`:

`$$s(t) = - \frac{1}{3} x^{3} + \frac{5}{2} x^2 $$`

Then the car's speed at 2s is:

`$$\begin{aligned} 
    v(t = 2) &
    = \frac{s(2 + \Delta t) - s(2)}{\Delta t} \\ &
    =  \frac{- \frac{1}{3} (2 + \Delta t)^{3} + \frac{5}{2} (2 + \Delta t)^2 + \frac{1}{3} 2^{3} - \frac{5}{2} 2^2}{\Delta t}\\ &
    = \frac{-\frac{1}{3}\Delta t^3 +6 \Delta t + \frac{1}{2} \Delta t^2}{\Delta t} \\ &
    = -\frac{1}{3}\Delta t^2 + \frac{1}{2} \Delta t + 6
\end{aligned}$$`

**Because `$\Delta t$` is extremely small, we can ignore `$-\frac{1}{3}\Delta t^2 + \frac{1}{2} \Delta t$`, so `$v(t = 2) = 6$`**. Let's plug in `$x = 0.01$` and see:


```julia
(g(2 + 0.01) - g(2))/0.01
```




    6.004966666666434



More generally, going back to the earlier question, what is the car's speed at second `$x$`?

`$$\begin{aligned} 
    v(t = x) &
    = \frac{s(x + \Delta t) - s(x)}{\Delta t} \\ &
    =  \frac{- \frac{1}{3} (x + \Delta t)^{3} + \frac{5}{2} (x + \Delta t)^2 + \frac{1}{3} x^{3} - \frac{5}{2} x^2}{\Delta t}\\ &
    = \frac{- x^2\Delta t - x \Delta t^2 - \frac{1}{3}\Delta t^3 + 5x \Delta t + \frac{5}{2} \Delta t^2}{\Delta t} \\ &
    = - x^2 - x \Delta t - \frac{1}{3} \Delta t^2 + 5x + \frac{2}{5} \Delta t
\end{aligned}$$`

Because `$\Delta t$` is tiny and can be ignored, the expression above simplifies to `$- x^2 + 5x$`. This is the **derivative** of `$s(t) = - \frac{1}{3} x^{3} + \frac{5}{2} x^2 $`, which can be written as

`$$s^\prime(x) = - x^2 + 5x$$`

That is:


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

*Figure 2*

Plugging in `$x =2$`, we get `$s^\prime(2) = - 2^2 + 5\cdot 2 = 6$`, the same result as above.

## Integration

{{<block class = "note">}}
Note: the images below are all screenshots from 3blue1brown's introductory calculus videos!
{{<end>}}

Now that we've covered differentiation, let's look at integration. Take the figure above, the one showing speed. Suppose we don't know the equation for the distance the car has traveled over time, and only know that the equation for its speed over time is

`$$f(x) = x (5 - x)$$`

From this, can you tell me the equation `$g(x)$` for the distance the car has traveled over time?

That's hard, so let's imagine that the car's speed over time looks like this:

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_11.png)

Then the distance is easy to work out: just multiply time by speed and add everything up

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_12.png)

If each time interval above gets shorter and shorter, this is what we get

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_13.png)

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_14.png)

If you understand this, then you'll see that the distance the car has traveled at some point in time, such as `$t = 2$`, is the area from `$t=0$` to `$t=2$` in Figure 2.

![](https://hongtaoh.com/media/enblog/calc-pics/Snip20220917_15.png)

As shown in the image above, let `$s(T)$` be distance as a function of time. Suppose a very small amount of time, `$dT$`, increases the distance by `$ds$`. `$ds$` corresponds to the area of the small highlighted rectangle. When `$dT$` is very small, that area can be approximated by `$dT * v(T)$`. So we have:

`$$\frac{ds}{dT} = v(T)$$`

From the definition of differentiation, we know that `$v(T)$` is the derivative of `$s(T)$`. So what function has the derivative `$f(x) = -x^2 + 5x$`? It should be

`$$g(x) = -\frac{1}{3}x^3 + \frac{5}{2}x^2 + c$$`

where `$c$` is a constant. Because `$g(0) = 0$` (at time 0, the distance traveled is 0), `$c = 0$`. So

`$$g(x) = -\frac{1}{3}x^3 + \frac{5}{2}x^2$$`

Why does this matter? It matters a great deal. Look at it another way. Suppose I asked you right at the start: for the function in Figure 2, how does the area from `$f(0)$` to `$f(x)$` depend on `$x$`? For example, what is the area from `$f(0)$` to `$f(4)$`? You'd probably have no idea where to begin. But once you understand integration, you know that the relationship between that area and the independent variable is simply the integral of the function. That makes it easy to solve.

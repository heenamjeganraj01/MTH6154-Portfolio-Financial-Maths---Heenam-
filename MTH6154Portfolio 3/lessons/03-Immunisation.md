# Week 3: Immunisation of Assets and Liabilities

## Summary

### 2.1 Measuring the Effect of Changing Interest Rates

**Immunisation** is a method used to reduce financial risk when interest rates change. 
For example, a company may receive money from investing, like **assets**. However, they also owe money in the future, which are **liabilities**. In order for the company to suffer no loss, we need to aim to ensure that its assets can still cover these payments if interest rates change. 

#### Present Value of Cash Flows

The **present value (PV)** tells us how much future payments are worth today.

Let $C_i$ be the payment received at time $t_i$, and $r$ the continuously compounded interest rate. Then:

$$
V(r)=\sum_{i=1}^{n}C_i e^{-rt_i}
$$

Here, $e^{-rt_i}$ is the discount factor. 

**Important Fact:** When interest rates increase, the present value of positive future payments decreases.

#### Effective Duration

**Effective duration** measures how volatile (sensitive to change) the present value of an investment is to changes in interest rates. It is given by the formula:

$$
\nu=-\frac{V'(r)}{V(r)}
$$

Here, $V'(r)$ is the derivative of present value with respect to the interest rate.

The **negative sign** makes effective duration positive because present value falls when interest rates rise. 

A **higher effective** duration means the investment is more volatile (affected) more by changes in interest rates. 

#### Duration

**Duration** measures the average time until payments are received, with payments worth more today given more importance. It is given by the formula:


$$
\tau=\frac{\sum_{i=1}^{n}t_i C_iD(t_i)}{V(r)}
$$

**For continuously compounded interest**:

$$
D(t_i)=e^{-rt_i}
$$

Therefore:

$$
\tau=\frac{\sum_{i=1}^{n}t_i C_i e^{-rt_i}}
{\sum_{i=1}^{n}C_i e^{-rt_i}}
$$

**Important Key Difference between Duration and Effective Duration:**
- **Duration** tells us the weighted average time until payments arrive.
- **Effective duration** tells us how much the present value responds to interest rate changes.

With **continuous compounding**, these two measures are equal:

$$
\nu=\tau
$$

**Important Fact:** With continuous compounding, duration stays the same even if the interest rate changes, as long as the payments stay the same. 

#### Convexity

**Convexity** measures how the sensitivity of present value changes when interest rates move. Duration shows how present value first reacts to interest rate changes, while convexity shows how that reaction changes as interest rates move. 

$$
c=\frac{V''(r)}{V(r)}
$$

Here, $V''(r)$ is the second derivative of present value.

For continuous compounding:

$$
c=\frac{\sum_{i=1}^{n}t_i^2 C_i e^{-rt_i}}{V(r)}
$$

This is a weighted average of the squared payment times.

If two investments have the same present value and duration, the one with higher convexity generally loses less value when interest rates rise and gains more when they fall (only conditional on small changes).

### 2.2 Redington Immunisation

**Redington immunisation** helps protect a company's assets against its future liabilities when interest rates change slightly.

Let:
- $V_A(r)$ = Present value of assets
- $V_L(r)$ = Present value of liabilities
- $\nu_A,\nu_L$ = Effective durations of assets and liabilities
- $c_A,c_L$ = Convexities of assets and liabilities
- $r_0$ = Initial interest rate

There are **three conditions** for Redington immunisation.

#### Condition 1: Zero-Order Immunisation

The present value of assets must equal the present value of liabilities at the initial interest rate.

$$
V_A(r_0)=V_L(r_0)
$$

This means the company initially has enough assets to cover what it owes.






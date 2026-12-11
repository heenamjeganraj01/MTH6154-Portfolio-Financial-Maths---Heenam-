# 5. Stochastic Interest Rates

**Definition:** Stochastic interest rates are **interest rates that are uncertain and change randomly, therefore they are not fixed**. In the previous chapters, we have been covering content where interest rates were known. In this chapter, we now use probability to estimate how much an investment could grow and how uncertain the final amount is.

## Fixed Interest Rate Model

In this model, the annual interest rate $\(R\)$ is random but stays the same throughout investment. Suppose we invest an amount $P$ for $T$ years:

$$
P(T)=P(1+R)^T
$$

As $R$ is not fixed, the final value is also **uncertain**. 

We can use the **expected value**, denoted as $E(x)$ to find the average amount we would receive if the investment was repeated multiple times:

$$
E[P(T)]=P\,E[(1+R)^T]
$$

which is the average final investment value, after taking into account different possible interest rates and the probabilities of them being set when investing. 

We can also use the **variance** to measure how the final values of the investment differs from its average (expected value) - the spread of the investment values around the expectation : 

$$
Var(P(T)) = P^2 Var((1+R)^T)
$$

The **standard deviation** is the square root of variance, and shows a more easier interpretation of the spread of the final investment values but in pounds $£$:

$$
SD(P(T)) = \sqrt{Var(P(T))}
$$

However, the average interest rate does not always give the same result as averaging the money you could potentially end up with, as different interest rates have different amounts of compound interest. 

## Doubling Time 

**Definition:** The time needed for an investment to double. 

Doubling time is given by the formula: 

$$
T=\frac{\ln 2}{\ln(1+R)}
$$

If $R$ is random, it means that doubling time is also random (uncertain), and its expected value is denoted by: 

$$
E[T]=E\left[\frac{\ln 2}{\ln(1+R)}\right]
$$

Again, this is different from calculating the doubling time using the average interest rate. 

## Varying Interest Rate Model

In this mode, the interest rate denoted as: $\(\R_i\)$ can change every year. We also assume that the interest rates are **independent** and **identically distributed (i.i.d)**, which means that one year's rate does not affect another year's interest rate and each year's interest rates have the same possible values and same chance of happening. 

## Growth of a Single Deposit

Let's say we invest an amount $P$ and leave it for $n$ years. The growth factor for £1 would be: 

$$
S_n=\prod_{i=0}^{n-1}(1+R_i)
$$

The symbol $\(\prod\)$ in the equation above means multiplying all the yearly growth factors together to get our final value of our investment: $\(PS_n\)$. 

If every year's interest rate, denoted as,$\(\R_i\)$, has mean $\(\mu\)$ and variance 
$\(\sigma^2\)$, we can say the following:

**Expected accumulated value:**

$$
E(PS_n)=P(1+\mu)^n
$$

**Variance of accumulated value:**


$$
{Var}(PS_n) = P^2 \left[((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}\right]
$$

which measures how much the final investment value can vary when interest rates change randomly each year. 

Where: 
- $P$: Money one invests at the start
- $S_n$: How much £1 grows after $n$ years
- $PS_n$: The final investment value
- $\(\mu\)$: Average yearly interest rate
- $\(\sigma^2\)$: Variance of the yearly interest rates (how spread out the rates are from the expected value)
- $m$: Number of years
- $Var(PS_n)$: How much the final investment value varies

The higher the variance of the interest rates, the uncertainty of how much money we will have at the end of the investment increases. 

### 4.2.2 Growth of Regular Deposits 

Up until now, we have been talking about investing once. What if we deposit an amount $P$ at the beginning of every year? 

If $A_n$ is the accumulated value after $n$ years, which is just before the next deposit. We start off with $A_0 = 0$:

$$
A_n=(A_{n-1}+P)(1+R_{n-1})
$$

which means we add the new deposit to our existing accumulated balance, before we apply that year's interest rate. 

To calculate the expected value:

$$
E[A_n]=(E[A_{n-1}]+P)(1+\mu)
$$

When the average interest rate is not zero, we can also calculate it directly like this:

$$
E[A_n]=P(1+\mu)\frac{(1+\mu)^n-1}{\mu}
$$

**Remark**: If $\(\mu=0\)$, then $\(E[A_n]=Pn\)$; which means that the expected value equals the total amount deposited. 

The variance can also be calculated using this formula:

$$
Var(A_n) = ((1+\mu)^2+\sigma^2)Var(A_{n-1})+\sigma^2(E[A_{n-1}]+P)^2
$$

which measures uncertainty that builds up as we deposit money each year. 

## Log-Normally Distributed Interest Rates

**Log-Normal Distribution** is useful for showing a clear picture for investment growth because the growth factor $\(1+R\)$ is always greater than or equal to 0. 

The variable $Y$ follows a log-normal distribution if its natural logarithm $(\lnY\)$ also follows a normal distribution: 

$$
Y = e^X
$$

where $X$ also follows a normal distribution. 

### Probability Density Function 

The **probability density function**, also denoted as: PDF**, is useful to describe how the possible values of a random variable is distributed.

For a log-normal variable $Y$, the formula to calculate the PDF is: 

$$
f_Y(y) = \frac{e^{-(\ln y-\mu)^2/(2\sigma^2)}}{y\sigma\sqrt{2\pi}}
$$

Where:
- $y$ = a possible positive value of $Y$.
- $\mu$ = mean of $\ln Y$.
- $\sigma$ = standard deviation of $\ln Y$.

This formula is conditional on $y>0$, otherwise the PDF is 0. 








# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

## Stochastic Interest Rates

**Definition:** Stochastic interest rates are **interest rates that are uncertain and change randomly, therefore they are not fixed**. In the previous chapters, we have been covering content where interest rates were known. In this chapter, we now use probability to estimate how much an investment could grow and how uncertain the final amount is.

## Fixed Interest Rate Model

In this model, the annual interest rate $\(R\)$ is random but stays the same throughout investment. Suppose we invest an amount $P$ for $T$ years:

$$
P(T)=P(1+R)^T
$$

As $R$ is not fixed, the final value is also **uncertain**. 

We can use the **expected value**, denoted as $E(x)$ to find the average amount we would receive if the investment was repeated multiple times:

$$
E[P(T)]=PE[(1+R)^T]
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

In this mode, the interest rate denoted as: $(R_i)$ can change every year. We also assume that the interest rates are **independent** and **identically distributed (i.i.d)**, which means that one year's rate does not affect another year's interest rate and each year's interest rates have the same possible values and same chance of happening. 

## Growth of a Single Deposit

Let's say we invest an amount $P$ and leave it for $n$ years. The growth factor for £1 would be: 

$$
S_n=\prod_{i=0}^{n-1}(1+R_i)
$$

where: 
- $S_n$: how much £1 grows after $n$ years
- $R_i$: interest rate in year $i$
- $n$: number of years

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

### Growth of Regular Deposits 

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
E[A_n]=\frac{P(1+\mu)((1+\mu)^n-1)}{\mu}
$$

**Remark**: If $\(\mu=0\)$, then $\(E[A_n]=Pn\)$; which means that the expected value equals the total amount deposited. 

The variance can also be calculated using this formula:

$$
Var(A_n) = ((1+\mu)^2+\sigma^2)Var(A_{n-1})+\sigma^2(E[A_{n-1}]+P)^2
$$

which measures uncertainty that builds up as we deposit money each year. 

## Log-Normally Distributed Interest Rates

**Log-Normal Distribution** is useful for showing a clear picture for investment growth because the growth factor $(1+R)$ is always greater than or equal to 0. 

The variable $Y$ follows a log-normal distribution if its natural logarithm $lnY$ also follows a normal distribution: 

$$
Y = e^X
$$

where $X$ also follows a normal distribution, with mean $\mu$ and variance $\sigma^2$. 

### Probability Density Function 

The **probability density function**, also denoted as: **PDF**, is useful to describe how the possible values of a random variable is distributed.

For a log-normal variable $Y$, the formula to calculate the PDF is: 

$$
f_Y(y) = \frac{e^{-(\ln y-\mu)^2/(2\sigma^2)}}{y\sigma\sqrt{2\pi}}
$$

Where:
- $y$ = a possible positive value of $Y$.
- $\mu$ = mean of $\ln Y$.
- $\sigma$ = standard deviation of $\ln Y$.

This formula is conditional on $y>0$, otherwise the PDF is 0. 


### Accumulated Investment Value 

When interest rates change every year, as discussed earlier, we multiply the yearly growth factors to find out how much our investment grows over the period. It is given by the formula: 

$$
S_n = (1+R_0)(1+R_1)\cdots(1+R_{n-1})
$$

where, $S_n$ is the total growth factor, $R_i$ is the interest rate in year $i$, and $n$ is the number of years.

If the yearly growth factor is independent and follows a log-normal distribution like $Y$, the total growth factor is also log-normal and can be written as: 

$$
S_n \sim LogNormal(n\mu,n\sigma^2)
$$

where, $\mu$ and $\sigma^2$ represent the mean and variance of the log taken off one year's growth factor. 

**Why is this useful?** It helps us model how investment grows even when interest rates are uncertain (a problem we faced earlier in our notes). 

### Calculating the Probability of Getting a Certain Amount

We can use the log-normal distribution to calculate the probability (chance) of getting a certain amount of money at the end of the investment time frame.

**Probability of finishing with £x or less:**

$$
Pr(PS_n \leq x) = \Phi\left(\frac{\ln(x/P)-n\mu}{\sigma\sqrt n}\right)
$$

Where:
- $P$ = initial investment.
- $x$ = amount we want to compare with.
- $n$ = number of years.
- $\Phi$ = standard normal cumulative distribution function, used to find probabilities.


**Probability of finishing with more than £x:**

$$
Pr(PS_n>x) = 1-\Phi\left(\frac{\ln(x/P)-n\mu}{\sigma\sqrt n}\right)
$$

**Remark: We subtract the probability from 1 as the investment must finish either above/or below the amount $x$. 

### How to calculate an Investment Value 

We looked at calculating the probability, now we can work backwards to find an investment value from a specific probability (given in the question). 

We use the following formula:

$$
x_\alpha = P e^{n\mu+\sigma\sqrt n\\Phi^{-1}(\alpha)}
$$

Where:
- $x_\alpha$ = investment value we want to find.
- $\alpha$ = probability of finishing at or below that value.
- $\Phi^{-1}(\alpha)$ = standard normal value for probability $\alpha$.


**Why is this useful?** Suppose we are given an alpha value of: $\alpha=0.25$, we can then find an amount that our investment will have a 75% chance of finishing with more than that amount. 

# My Example - Saving for a Trip to Tokyo 

### Question 

Daniel is saving for a trip to Japan. He invests **£2,000** into a savings account for **3 years**. 

The annual interest rate changes randomly each year. Assume the yearly rates are independent and have the following attributes: 

- Mean interest rate: $\mu = 0.05$ (5%)
- Variance: $\sigma^2 = 0.0004$
- Initial investment: $P = £2,000$
- Investment period: $n = 3$ years


**Calculate:**

1. The expected investment value after 3 years.
2. The variance and standard deviation of the final investment value.
3. Explain what the results mean.

### Solution

**Step 1: Calculate Question 1. (Expected Investment Value)**

We use the formula to calculate Expected Investment Value: 

$$
E[PS_n] = P(1+\mu)^n
$$

We then substitute the following values given to us from the question: 

$$
E[PS_3] = 2000(1+0.05)^3
$$

$$
= 2000(1.05)^3
$$

$$
= £2,315.25
$$

Therefore, Daniel expects to have **£2,315.25** after 3 years. 

**Step 2: Calculate Question 2. (Variance)**

To calculate the variance, we use the following formula: 

$$
Var(PS_n) = P^2[((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}]
$$

We then substitute the values given to us from the question 

$$
Var(PS_3) = 2000^2[((1.05)^2+0.0004)^3-(1.05)^6]
$$

$$
= 4,000,000[(1.1029)^3-(1.05)^6]
$$

To get approximately: 

$$
\approx 5,844.67
$$

**Step 3: Finish Calculating Question 2. (Standard Deviation):**

From our summary notes, we know that standard deviation is the square root of variance. So we can use the following formula:

$$
SD(PS_3) = \sqrt{Var(PS_3)}
$$

$$
= \sqrt{5844.67}
$$

To get approximately: 

$$
\approx £76.45
$$

**Step 4: Calculate Question 3. (What do the results mean?)**

Daniel's expected investment value after t = 3 (years) is: **£2,315.25**, to 2dp. 
The standard deviation of approximately **£76.45** tells us how much the final value varies from the expected amount, and therefore Daniel can estimate how much money he might have for his trip and how volatile that amount is. 


# Solved Exercises

## Exercise 1 - Continuously Compounded Interest Rates and Effective Annual Interest Rates

### Question 

The annual interest rate $R$ is random and can take two possible values:

- 3% with probability 0.3
- 3.5% with probability 0.7

An amount of £$P$ is deposited in one year's time for a period of one year.

Calculate the possible final investment values and their expected values when:

1. $R$ is a continuously compounded interest rate.
2. $R$ is an effective annual interest rate.

### Solution 

**Step 1: Calculate Question 1 (Final Investment Value for Continuous Compounded Interest Rate)**

As we know investment grows by a factor of $e^R$, with continuous compounding. 

We can use the formula: 

$$
A = Pe^R
$$

If interest rate is 3%, we substitute:

$$
A = Pe^{0.03}
$$

$$
= 1.030455P
$$

If the interest rate is 3.5%, we substitute:

$$
A = Pe^{0.035}
$$

$$
= 1.035620P
$$

Final investment value: 
 - $1.030455P$ with probability 0.3
 - $1.035620P$ with probability 0.7

**Step 2: Finish Question 1 (Expected Final Value for Continuous Compounded Interest Rate)**

To find expectation, we multiply the final amounts by their probabilities and add them up together: 

$$
E(Pe^R) = 0.3(1.030455P) + 0.7(1.035620P)
$$

We then factor out $P$:

$$
= P[0.3(1.030455)+0.7(1.035620)]
$$

$$
= P[0.309137+0.724934]
$$

Final answer: 

$$
= 1.034070P
$$

**Step 3: Calculate Question 2 (Final Investment Value for Effective Annual Interest Rate)**

If we have an **effective annual interest rate**, from our notes, investment grows by a factor of $(1+R)$. 

We can use the following formula, as T = 1: 

$$
A=P(1+R)
$$

If the interest rate is 3%, we substitute:

$$
A=P(1+0.03)
$$

$$
=1.03P
$$

If the interest rate is 3.5%, we substitute:

$$
A=P(1+0.035)
$$

$$
=1.035P
$$



Final investment value: 
 - $1.03P$ with probability 0.3
 - $1.035P$ with probability 0.7

**Step 4: Finish Question 2 (Expected Final Value for Effective Annual Interest Rate)**

We do the same as we did for the **Continuously compounded interest rate** in Question 1: 

$$
E(P(1+R))=0.3(1.03P)+0.7(1.035P)
$$

We then factor out $P$:

$$
=P[0.3(1.03)+0.7(1.035)]
$$

$$
=P[0.309+0.7245]
$$

Final answer: 

$$
= 1.0335P
$$

### Conclusion 

The expected final amounts are:

| Interest Rate Method | Expected Final Amount |
|---|---|
| Continuous compounding | $1.034070P$ |
| Effective annual interest | $1.0335P$ |

We can see **continuous compounding** gives us a slightly higher expected value because interest is compounded continuously rather than using an **effective annual growth factor** of $(1+R)$. 


## Exercise 2 - Random Interest Rates

### Question 

An investment has a random annual interest rate $R$:

- 3% with probability 0.3
- 3.5% with probability 0.7

The interest is compounded continuously, meaning the investment grows by a factor of $e^R$ over one year.

Calculate:

1. The expected interest rate $E(R)$.
2. The growth factor using the expected interest rate, $e^{E(R)}$.
3. The expected growth factor, $E(e^R)$.
4. Explain whether the answers to (b) and (c) should be equal.


### Solution 

**Calculate Question 1. (the expected interest rate)**

In this example, the expected interest rate is found by multiplying each possible outcome by its probability and then we add them together to get: 

$$
E(R)=0.3(0.03)+0.7(0.035)
$$

$$
=0.009+0.0245
$$

Final answer: 

$$
0.0335=3.35\%
$$

Therefore, the expected annual interest rate is **$3.5%$**. 

**Calculate Question 2. (the growth factor)**

As the interest rate is compounded continuously, we use the following formula for growth rate: $e^R$.
We use our answer from Question 1 to calculate the growth rate: 

$$
e^{E(R)}=e^{0.0335}
$$

$$
1.034067
$$

This means that an investment would grow by **3.41**, to 2dp in one year if the interest rate was fixed at the expected value of **3.35%**. 

**Calculate Question 3. (the expected growth factor)**

In this question, we do not use the expected interest rate. Now, we calculate the growth factor for each possible interest rate and then multiply by its probability. We use the following formula: 

$$
E(e^R)=0.3e^{0.03}+0.7e^{0.035}
$$

We calculate each growth factor: 

$$
e^{0.03}\approx1.030455
$$

$$
e^{0.035}\approx1.035620
$$

We use an approximate here as we want our answer to be as mathematically accurate as possible. 

We then substitute by multiplying them with their probabilities : 

$$
E(e^R)=0.3(1.030455)+0.7(1.035620)
$$

$$
=0.309137+0.724934
$$

Final answer: 

$$
{1.034070}
$$

Therefore, we get an expected growth rate of **1.04** to 2dp. 

**Calculate Question 4. (Should the answers to Question 2&3 be equal?)**

No. As from our calculations, we get: 

$$
e^{E(R)}\approx1.034067
$$

$$
E(e^R)\approx1.034070
$$

The values are close but not the same. 

## Spreadsheet 

[Download the Week 5 Stochastic Interest Rate Simulator](../../spreadsheets/05-StochasticInterestRates.xlsx)

### What The Spreadsheet Does 

This spreadsheet shows the student how savings grow when interest rates are not constant and change randomly. 

The spreadsheet models a scenario where someone invests **£2,500 for five years**. Instead of receiving the same interest rate every year, the rate changes randomly (this is where I use the RAND function in Excel). 

The student can use this spreadsheet to see how these changes affect the person's final savings and they can compare different possible results. 

### How To Use Spreadsheet 

I highlighted the cells, that the student can change, in **light blue**: 

- **C6- Initial Savings (£):** You can change how much money you start off with.
- **C7 - Expected Interest Rate (%):** You can change the average interest rate you expected to get
- **C8 - Rate Uncertainty (%):** You can change how much interest rate can fluctuate every year.

### What The Results Mean 

- **Random Interest Rate Example:** It shows how changing yearly interest rates can affect savings over t=5 (years).
- **Simulator Table:** It shows a combination of 20 possible final savings amounts where each has different random interest rates.
- **Average Final Savings:** It shows the average savings from all 20 simulations.
- **Min and Max Savings:** It shows the highest and lowest possible savings amounts.
- **Standard Deviation**: It shows the spread of the final savings (how much they vary).
- **Fixed-Rate Comparison:** It shows the final savings amounts if the interest rate is fixed at **4%**. A useful comparison factor to interest rates that can change.
- **Graph-Histogram:** It shows the amount of times different savings amounts appear. The tallest bar in the histogram represents the most common amounts that appear.

### Spreadsheet Exercises 


### Changing the Initial Savings
1. You can change **C6** from **£2,500 to £5,000**.
   - **Expected Result:** You will see the final savings increase.

### Changing the Expected Interest Rate
2. You can change **C7** from **4% to 8%**.
   - **Expected Result:** You will see that the higher interest rate increases the final savings amount, as a higher interest rate means the amount grows faster.

### Change the Uncertainty 
3. You can change **C8** from **2% to 4%**.
   - **Expected Result:** The final savings amount has a higher variance and becomes more spread out, therefore the bars from the **histogram** will be more spread out.


  
 










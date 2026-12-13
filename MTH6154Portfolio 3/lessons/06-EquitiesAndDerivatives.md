# 6. Equities and Derivatives

[Back to contents](../README.md)

## Summary

### Log-Normal Distribution 

**Definition:** A log-normal distribution models positive values, such as investment growth. It is useful as investment can grow by different magnitudes but their value cannot be negative: 

$$
\ln(Y) \sim N(\mu,\sigma^2)
$$

This shows that the **$log(Y)$** follows a normal distribution, where $\mu$ is its mean and $\sigma^2$ is its variance. 

When interest rates change each year, we multiply each year's growth factors. This is useful to find how much the investment has grown overall:

$$
S_n = (1+R_1)(1+R_2)\cdots(1+R_n)
$$

Here, $R_1,\ldots,R_n$ represent the yearly interest rates, and $S_n$ represents the total growth factor after $n$ years. 


If the yearly growth factors are **independent**, and also have the **same-log** distribution, we can say the following: 

$$
\ln(S_n) \sim N(n\mu,n\sigma^2)
$$

which helps us understand how uncertainty in investment growth builds over time. 

### Shares 

**Definition:** A **share** represents part ownership of a company. Investors make money by: **dividends** (which are payments made to shareholders) or **capital gains** (which means selling shares for more than they are paid). 

#### Short-Selling 

**Definition:** **Short-selling** means borrowing shares and selling them, hoping to buy them back at a lower price. However, if the price rises, the investors lose money. Investors would most typically short-sell when they expect the price of the share to fall. 

### Forward Contract

**Definition:** A **forward contract** is an agreement between **2** people to buy or sell an asset at a **fixed price** on a date in the future. It is useful for investors to lock in a price and reduce uncertainty. There are two sides to an agreement: 

- **Long Forward:** You agree to **buy** the share at the agreed price in the future. You benefit if the share price increases (do not have to pay the high price).
- **Short Forward:** You agree to **sell** the share at the agreed price in the future. You benefit only if the share price falls (selling a low-value asset).


A **fair-forward** price is the price the buyer and seller agree to pay for a share at a future date assuming no dividends, which is determined by: 

$$
F = S(0)e^{rT}
$$

where, $F$ is the agreed future price, $S(0)$ is today's share price, $r$ is the continuous interest rate, and $T$ is the time until expiry.

#### Payoff 

**Definition:** The **payoff** is the money gained or lost when the forward contract ends. A long forward makes money if the share price rises above the agreed price ($F$), while a short forward makes money if it falls below the agreed price ($F$): 

$$
\text{Long Payoff} = S(T)-F
$$

$$
\text{Short Payoff} = F-S(T)
$$

where $S(T)$ is the share price at expiry. 

**insert diagram**



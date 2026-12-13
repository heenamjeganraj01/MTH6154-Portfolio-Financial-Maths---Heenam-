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


### Options 

**Definition:** An **option** gives the buyer the right, but not an obligation, to buy or sell an asset at an agreed price. 

Below, are some key definitions of concepts that are important to understand for **Options**: 

- **Call**: Means the right to buy.
- **Put**: Means the right to sell.
- **Strike Price ($K$):** Means the agreed buying or selling price.
- **Premium**: Means the amount paid upfront to buy an option, even if the option is never used.
- **Expiry**: Means the date when the option ends.
- **European**: Can only be used at expiry.
- **American**: Can be used any time up to expiry.


#### Call Option 

A **call option** is useful when the investor expects the share price to rise. This means the buyer benefits only if the market price > strike price. It is given by the formula: 

$$
\text{Call Payoff} = \max(S(T)-K,0)
$$

which means you subtract the **strike price from the final share** price, but if the answer is negative you use **0**. 

**inseert call diagram** 

#### Put Option 

A **put option** is useful when the investor expects the share price to fall. This allows the buyer to sell at the agreed **strike price** even when the market price is lower. It is given by the formula:

$$
\text{Put Payoff} = \max(K-S(T),0)
$$

which means you subtract the **final share price from the strike price**, but if the answer is negative, you use **0**. 

**insert put payoff here**


#### Difference Between Payoff and Profit 

**Payoff** is the amount received at **expiry**. However, **profit** is the payoff minus the **premium** (which is the cost of buying the option). 

If we ignore any interest on premium, we get: 

$$
\text{Call Profit} = \text{Call Payoff} - c
$$

$$
\text{Put Profit} = \text{Put Payoff} - p
$$

where, $c$ and $p$ are the **call and put premiums**. 

**Remark:** An option can have a positive payoff but still make a loss if the payoff is smaller than its premium. 

### Model-Independent Pricing 

#### No Arbitrage Principal 

The **no arbitrage principal** means that investors should not be able to make any guaranteed profits without risk or investing money. 

For example: 

Suppose the same shares cost: 
- £100 in Market A
- £110 in Market B

An investor here, could buy it for a lower price: £100 and sell it for a higher price: £110, and make a guaranteed **£10** profit. This is called **arbitrage**. The **no-arbitrage principal** states that opportunities like this cannot take place, which leads us to: **Put-call principal**. 

**Put-call principal** means two investment combinations that give the same final value must be **priced the same** today. Otherwise, investors can make an **arbitrage profit** like we saw in the example earlier. 

It is given by the formula: 

$$
P + S(0) = C + K D(T)
$$

where: 
- $P$: Means today's put price.
- $C$: Means today's call price.
- $S(0)$: Means today's share price.
- $K$: Means strike price.
- $D(T)$: Means discount factor to expiry.

  The two sides of the equation above must give the same value at expiry, otherwise the **no arbitrage principal** will be contradicted.

  




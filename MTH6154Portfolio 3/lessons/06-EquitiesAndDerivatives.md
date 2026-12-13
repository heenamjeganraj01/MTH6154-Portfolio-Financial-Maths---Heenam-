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


If the yearly growth factors are **independent**, and also have the **same-log normal** distribution, we can say the following: 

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

I inserted a payoff diagram of a **call option payoff**:

![Call Option Payoff Diagram](../images/06-CallOptionPayoff.png)

#### Put Option 

A **put option** is useful when the investor expects the share price to fall. This allows the buyer to sell at the agreed **strike price** even when the market price is lower. It is given by the formula:

$$
\text{Put Payoff} = \max(K-S(T),0)
$$

which means you subtract the **final share price from the strike price**, but if the answer is negative, you use **0**. 

I inserted a payoff diagram of a **put option payoff**:

![Put Option Payoff Diagram](../images/06-PutOptionPayoff.png)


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

An investor here, could buy it for a lower price: £100 and sell it for a higher price: £110, and make a guaranteed **£10** profit. This is called **arbitrage**. The **no-arbitrage principal** states that opportunities like this cannot take place, which leads us to: **Put-Call Parity principal**. 

**Put-call parity** means two investment combinations that give the same final value must be **priced the same** today. Otherwise, investors can make an **arbitrage profit** like we saw in the example earlier. 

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

  
## My Own Example - Pricing Forward Contract for Bank of England Interest Rates

### Question 

Suppose an investor is considering a six-month forward contract to buy a share in a company that is British. 

The share currently costs £80. Using a Bank of England Annual Interest Rate of **4.00%**, where you assume the interest rate is continuously compounded and the share pays no dividends. Calculate the following: 

1. The fair forward price for the six-month contract.
2. The long forward payoff if the share price rises to £90 at expiry.
3. The short forward payoff if the share price falls to £70 at expiry.
4. Draw a payoff diagram showing how the long and short forward payoffs change with the share price at expiry.

**Source:** [Bank of England – November 2026 Monetary Policy Summary](https://www.bankofengland.co.uk/monetary-policy-summary-and-minutes/2026/november-2026)

** The interest rate is only quoted from the source, all other values are hypothetical.**

### Step 1: We Calculate Question 1 (Fair Forward Price)

Fair Forward Price is the price agreed today for buying the share in the future period (6 months): 

From the information in the question, we can define the following variables: 

- $S(0) = £80$: current share price
- $r = 0.04$: annual interest rate (compounded continuously)
- $T = 0.5$: time until expiry in years
- $F$: fair forward price

We can use the formula: 

$$
F = S(0)e^{rT}
$$

We then substitute:

$$
F = 80e^{0.04 \times 0.5}
$$

$$
F = 80e^{0.02}
$$

To get:

$$
F = £81.62
$$

where the fair forward price is greater than £80 because the payment is not made until 6 months after. 


### Step 2: Calculate Question 2 (Long Forward Payoff)

A long forward payoff means the investor is agreeing to buy the share at the forward price of £81.62. 

In the question, the share price rises to **£90** at expiry. We can therefore substitute the values and use: 


$$
\text{Long Payoff} = S(T) - F
$$

Here, $S(T)$ is the share price at expiry.

We then substitute:

$$
= 90 - 81.62
$$

To get: 

$$
{\text{Long Payoff} = £8.38}
$$

We can see the buyer gains **£8.38** because they can buy the share for £81.62 when it’s sold at £90 in the market. 

### Step 3: Calculate Question 3 (Short Forward Payoff) 

A short forward payoff means the investor agrees to sell the share at the forward price of £81.62. 

In the question, the share price has **fallen** to **£70** at expiry. We can use the formula: 

$$
\text{Short Payoff} = F - S(T)
$$

We then substitute:

$$
= 81.62 - 70
$$

To get: 

$$
{\text{Short Payoff} = £11.62}
$$

We can see the seller gains **£11.62** as they can sell the shares for £81.62 (a higher price) when it's bought at £70 in the market. 


#### Step 4: Calculate Question 4 (Forward Contract Payoff Diagram)

I generated the payoff diagram on Excel, which shows how the buyer's and seller's gains or losses change as the share price changes at expiry. 


![Forward Contract Payoff Diagram](../images/06-ForwardContractPayoff.png)

#### Payoff Diagram Clarification 

- **long forward**: Line slopes upwards as the buyer benefits when share prices rise.
- **short forward*: Line slopes downwards as the seller benefits when share prices fall.

When both lines **cross** at **£81.62**, neither makes a gain or loss. 


# Solved Exercises 

## Exercise 1 - Definitions 

### Question

Briefly explain what is meant by:

1. A forward contract.
2. A European call option.
3. An American put option.


### Question 1: Forward Contract 

A **forward contract** is an agreement between two people to buy or sell an asset at a fixed price in the future. It has the following attributes: 

- The price $F$ is agreed today.
- The actual buying and selling takes place at a later date.
- No money is usually exchanged when the contract is first agreed on.
- It is an agreement between two parties so they both have to complete the transaction.

### Question 2: European Call Option 

An **European Call** option gives the holder a **right**, but they are not forced to **buy** an asset at a **fixed strike price $K$**, only on the **expiry date $T$**. It has the following attributes: 

- The holder can choose whether or not to go ahead with the option.
- The option can only be carried out on the expiry date.
- The holder usually pays **premium** for this right.


### Question 3: American Put Option

An **American Put Option** gives the holder the **right**, but they are not forced to, **sell** an asset at a fixed **strike price** at expiry date **$T$**. It has the following attributes: 

- The seller can choose whether or not to go ahead with the option.
- The option can only be carried out at any time up to and including the expiry date.
- The holder usually pays premium for this right.


## Exercise 4 - Put-Call Parity 

### Question

Suppose a stock is currently trading at £12. European call and put options on this stock have a maturity of $T=10$ years and a strike price of $K=£30$.

The current call option price is £12.50, while the put option price is £14.50.

Assuming interest is continuously compounded, use put-call parity to calculate the annual interest rate.

### Step 1: List out all key information form question

- $S(0)=£12$: Current stock price
- $K=£30$: Strike price
- $C=£12.50$: Call option price
- $P=£14.50$: Put option price
- $T=10$: Time to maturity in years
- $r$: Unknown annual interest rate

### Step 2: Put-Call Parity 

For European options, where we assume there are no dividends, the put-clarity states:

$$
P+S(0)=C+Ke^{-rT}
$$

where, $e^{-rT}$ represents the discount factor used to calculate the present value of strike price in the future. 

### Step 3 - Substituting Values into Equation 

We the substitute the values given from our question into the equation above:

$$
14.5+12=12.5+30e^{-10r}
$$

We then simplify:

$$
26.5=12.5+30e^{-10r}
$$

We then subtract $12.5$ from both sides:

$$
26.5-12.5=30e^{-10r}
$$

To get:

$$
14=30e^{-10r}
$$

### Step 4: Rearrange the Equation

We then divide both sides by $30$:

$$
e^{-10r}=\frac{14}{30}
$$

$$
e^{-10r}=\frac{7}{15}
$$

$$
e^{-10r}\approx0.4667
$$

### Step 5: Take Natural Logarithms

Since $r$ is in the exponent, we must take the natural logarithm of both sides:

$$
\ln(e^{-10r})=\ln\left(\frac{7}{15}\right)
$$

We useL: $\ln(e^x)=x$:

$$
-10r=\ln\left(\frac{7}{15}\right)
$$

$$
-10r\approx-0.76214
$$

### Step 6: Calculate the Interest Rate

We then divide both sides by $-10$:

$$
r=\frac{-0.76214}{-10}
$$

$$
r\approx0.076214
$$

We then convert to a percentage:

$$
r=0.076214\times100
$$

$$
r\approx7.62\%
$$

### Conclusion 

The annual continuously compounded interest rate is **7.62%** to 2dp - assuming no dividends. 

## Spreadsheet 

[Open Week 6 Interactive Spreadsheet](../spreadsheets/06-EquitiesAndDerivatives.xlsx)

### What the Spreadsheet Does 

The spreadsheet models and shows how forward contracts, call options, and put options work. It calculates their payoffs and profits and uses graphs to show how they change alongside share prices. 


### How to Use Spreadsheet 

I have highlighted the cells students can change in **light blue**: 

- **B5: Current Share Price** - It changes the fair forward price.
- **B6:Interest Rate** - It changes the forward price and forward payoffs.
- **B7: Time to Maturity** - It changes the fair forward price.
- **B8: Strike Price** - It changes the call and put options payoffs (and their graph).
- **B9: Call Premium** - It changes the call option profit.
- **B10: Put Premium** - It changes the put option profit.
- **B11:Predicted Future Share Price** - It updates the Scenario Calc to compare payoffs and profits of all three contracts.

### What Results Mean 

- **Forward Contract Graph:** The upward line of the graph shows the buyer gains money when the future share price rises above **£81.62**. The downwards line shows that the seller gains when the share price falls below **£81.62**. When both lines meet neither suffers from gain or loss.
- **Call Option graph:** A call option lets you buy a share at a fixed price (£80). If the share price rises above £80, the payoff increases because you can buy the share for less than its market value. Below £80, the payoff is zero.
- **Put Option Graph:** A put option lets you sell also at a fixed price (£80). If the share prices fall below £80, the payoff increases because you can sell for more than £80 (a higher price than market value). Above £80, the payoff is zero.
- **Profit Columns**: The spreadsheet subtracts the option premium from the payoff to show the profit or loss.
- **Scenario Calc:** Compares the three contracts using the predicted future share price at the start of the spreadsheet. 



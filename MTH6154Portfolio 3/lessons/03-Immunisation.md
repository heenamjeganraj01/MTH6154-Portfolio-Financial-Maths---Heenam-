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
Here, $n$ is the total number of future payments.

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

Here, $V''(r)$ is the second derivative of present value with respect to the interest rate. This helps us measure how the volatility of the PV changes. 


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

The **present value** of assets must equal the present value of **liabilities** at the **initial interest rate**.

$$
V_A(r_0)=V_L(r_0)
$$

This means the company initially has enough assets to cover what it owes.


#### Condition 2: First-Order Immunisation

The **effective durations** of **assets** and **liabilities** must match.

$$
\nu_A=\nu_L
$$

In simpler words, this means that the PV of assets and liabilities initially changes at the same rate when interest rates change. 

With continuous compounding, this also means:

$$
\tau_A=\tau_L
$$

However, matching PV of assets and liabilities alone is not enough because assets and liabilities might react differently to a changing interest rate. Therefore, the last condition is also needed. 

#### Condition 3: Convexity

The convexity of assets must be at least as large as the convexity of liabilities.

$$
c_A\geq c_L
$$

This helps ensure that the assets can still cover the liabilities in the future when interest rates change slightly. 

#### Why Do These Conditions Work?

We can use a **Taylor approximation** to estimate how present value changes when the interest rate moves from $r_0$ to $r_0+\varepsilon$.

For a small change $\varepsilon$:

$$
V(r_0+\varepsilon)\approx V(r_0)+V'(r_0)\varepsilon+\frac{1}{2}V''(r_0)\varepsilon^2
$$

In the formula, $\varepsilon$ represents a small change in the interest rate, so $r_0+\varepsilon$ is the new interest rate.


This has three parts:

- $V(r_0)$ is the original present value.
- $V'(r_0)\varepsilon$ estimates the first effect of the interest rate change.
- $\frac{1}{2}V''(r_0)\varepsilon^2$ accounts for the convexity (helps explain how the effect of interest rate changes on PV can vary).

If the present values and effective durations of assets and liabilities match, their first two terms cancel when we subtract liabilities from assets.

We are left with:

$$
V_A(r_0+\varepsilon)-V_L(r_0+\varepsilon)
\approx\frac{1}{2}V_A(r_0)(c_A-c_L)\varepsilon^2
$$

Since $\varepsilon^2$ is always greater than or equal to zero, having $c_A\geq c_L$ helps ensure assets can still cover the liability cost after interest rate fluctuation. 

### 2.3 Immunisation applied to real-world scenario

In the real world, a company can combine different investments, such as **zero-coupon bonds**, to cover its future liabilities.

A zero-coupon bond pays only at maturity (the date when the bond ends and the final payment is made), so: duration = number of years until the bond is paid. 

Example: A company a buy a bond that promises to pay £10,000 in 3 years despite the change in interest. 
- Year 1: The company receives £0.
- Year 2: The company receives £0.
- Year 3: The company receives £10,000.

### Why this might not work? 

However, suppose the company needs to pay an amount $£P$ in year 2, and an amount $£Z$ in year 4. 

A bond paying £10,000 only in year 3 would not work perfectly because the company needs money earlier (in year 2). 

**Important Note:** This means matching duration alone does not guarantee that assets will cover liabilities at every payment date.

### 2.4 Immunisation with Annual Compounding

Up until now, we have assumed interest is compounded continuously. However, this might not always be the case. If interest is compounded **annually**, the formula can change:

#### Present Value

For annual compounding:

$$
V(r)=\sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}}
$$

Differentiating with respect to the interest rate:

$$
V'(r)=-\sum_{i=1}^{n}\frac{t_iC_i}{(1+r)^{t_i+1}}
$$

Differentiating again:

$$
V''(r)=\sum_{i=1}^{n}\frac{t_i(t_i+1)C_i}{(1+r)^{t_i+2}}
$$

#### Duration and Effective Duration

Duration is still the weighted average payment time:

$$
\tau=\frac{\sum_{i=1}^{n}t_iC_i(1+r)^{-t_i}}{V(r)}
$$

Effective duration is:

$$
\nu=-\frac{V'(r)}{V(r)}
$$

Substituting the derivative gives:

$$
\nu=\frac{\tau}{1+r}
$$

The main difference from continuous compounding is: 

- **Continuous compounding:** $\nu=\tau$
- **Annual compounding:** $\nu=\frac{\tau}{1+r}$

#### Convexity with Annual Compounding

$$
c=\frac{V''(r)}{V(r)}
$$

Therefore:

$$
c=\frac{\sum_{i=1}^{n}t_i(t_i+1)C_i(1+r)^{-t_i-2}}{V(r)}
$$

The same three Redington immunisation conditions apply: equal present values, matching effective durations and assets can cover liabilities dependent on interest rate change (enough convexity). 

### Conclusion

To summarise, **immunisation** reduces the risk of changing interest rates by matching assets with future liabilities. **Duration** tells us when payments are received, **effective duration** measures interest rate sensitivity, and **convexity** helps us predict how the PV changes when interest rates rise of fall, making it easier to protect assets. 

By combining these three ideas, Redington immunisation helps companies keep enough assets to cover their liabilities when interest rates change slightly.


## Worked Example: Funding a Music Festival

An art festival gallery must pay **£10,000 in 3 years** to book a famous artist. The company wants to invest in bonds today so that small changes in interest rates do not prevent it from making this payment.

The continuously compounded interest rate is **5% per year**.

The company invests in two zero-coupon bonds:

- **Bond A:** Pays approximately £4,524.19 in Year 1.
- **Bond B:** Pays approximately £5,525.85 in Year 5.

We want to check whether these bonds can protect the company against small interest rate changes using **Redington immunisation**.

### Step 1: Draw the Cash-Flow Timeline

         £4,524.19
         ↑ 
         |
|--------|--------|-------|-------|--------|
t=0      t=1      t=2     |     t=4      t=5
                            

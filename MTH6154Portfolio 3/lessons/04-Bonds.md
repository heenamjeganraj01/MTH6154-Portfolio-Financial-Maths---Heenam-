# 4. Bonds Pricing and Interest Rates 

[Back to contents](../README.md)

## Summary


## Bonds 

**Key Definition:** A **bond** represents money lent by an investor to a government or company. In return, the investor receives regular payments (interest accounted for) called **coupons**, followed by a final repayment when the bond matures. 

Some important definitions: 

- **Issue Price:** The price paid when the bond is first sold.
- **Face Value (F):** The stated value of a bond, this amount is usually used to calculate coupons.
- **Maturity (T):** The time when the bond expires.
- **Coupons (C):** The regular interest payment to the investor.
- **Coupon rate (c):** The annual interest rate applied to the stated value of the bond.
- **Redemption payment (RP):** The amount repaid at maturity
- **Zero-coupon bond:** A bond that pays no coupons; only a payment at maturity date.

If a bond pays $m$ coupons a year, then the formula is:

$$
C=\frac{Fc}{m}
$$

Here, $C$ is each coupon payment, $F$ is the Face Value, $c$ is the annual coupon rate and $m$ is the number of payments per year. 

### Present Value of a Bond 

A bond's price is the **Present Value (PV) of all its future payments**.

For a bond paying annual coupons over £T$ years at an annual effective interest rate $r$, we get:

$$
PV=\sum_{t=1}^{T}\frac{C}{(1+r)^t}+\frac{RP}{(1+r)^T}
$$

For a zero-coupon bond:

$$
PV=\frac{F}{(1+r)^T}
$$

We then introduce **Discount Factors** (covered in the previous notes):

$$
PV=\sum_{i=1}^{n}D(t_i)C_i+D(T)RP
$$

Where: 
- $PV$ = Present Value or the price of the bond
- $C_i$ = Coupon paid at time $t_i$
- $D(t_i)$ = Discount Factor for time $t_i$
- $RP$ = Redemption payment at maturity T
- $n$ = number of coupon payments.

**Remark: When interest rates rise, the **Present Value** of **Fixed Future Payments** (payments the bondholder receives later) falls, so the bond price decreases.** 

## Arbitrage and the Law of One Price 

**Definition:** **Arbitrage** means making a guaranteed profit without taking financial risk or needing to invest money overall. 

**Example:** If two investments produce identical future payments but have different prices, an investor would prefer to buy the cheaper investment and sell the more expensive one. 

### Conditions for Arbitrage 

There are conditions for an Arbitrage Opportunity:
- No positive initial cost.
- No possibility of negative future payoff.
- A positive payoff in at least one possible outcome.

These conditions can be written as using the following formula: 

$$
P(0)\leq 0
$$

$$
P(T)\geq 0
$$

**Condition:** Either P(0) has to be strictly negative or P(T) strictly positive in at least one possible outcome. 

Where: 
- P(0) = initial cost of the portfolio (a collection of investments owned by a person or company)
- P(T) = portfolio value at future time $T$

### Law of one Price 

**Definition**: The **Law of One Price** says that two investments that produce identical future cash flows must have the same Price, $P$. 

$$
P_A=P_B
$$

Here, P_A and P_B are the prices of the two investments.

### Replicating Portfolios

**Definition:** A replicating portfolio is a combination of investments that produces the same future payments as another investment.

If both, Investment A and Investment B, have identical cash flows, they must have the same price. Otherwise, investors would buy the cheaper option and sell the more expensive one. 

This is the reason why a bond's price equals the PV of its future payments. 

### Bond Yield 

**Definition:** The bond yield is the annual effective rate, $r$, that makes the PV of the bond's payments equal to its price in the market. It is given by the formula: 

$$
P_B=\sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}}+\frac{RP}{(1+r)^T}
$$

Where:
- $P_B$ = market price of the bond.
- £C_i£ = coupon paid at time t_i.
- $r$ = bond yield, the variable which we solve for.
- $RP$ = redemption payment at maturity T (money the bondholder receives when the bond reaches its maturity rate)

The yield of a bond is also the bond's **internal rate of return (IRR)**, assuming all the payments are made successfully. 

### Spot Rates

A **spot rate** is the effective annual interest rate for an investment starting today and ending at a specific maturity. 

For example, if $r_T$ is the nominal annual interest rate compounded $T$ times per year, the equivalent annual spot rate $s_T$ is:

$$
s_T=\left(1+\frac{r_T}{T}\right)^T-1
$$

or: 

$$
1+s_T=\left(1+\frac{r_T}{T}\right)^T
$$

Where:
- $s_T$ = effective annual spot rate for maturity T.
- $r_T$ = nominal annual interest rate (usually already given to us).
- T = maturity in years and number of compounding periods per year for this investment

The **spot rate curve** is used to tell us how the spot rates change with maturity. 

### Discount Factors and Spot Rates 

**Definition**: A discount factor tells us how much a future payment is worth today. 

We can use the **spot rate** to calculate: 

$$
D(T)=\frac{1}{(1+s_T)^T}
$$

We can then rearrange to find the **spot rate**:

$$
s_T=D(T)^{-1/T}-1
$$

Where:
- $D(T)$ = discount factor for maturity T.
- $s_T$ = effective annual spot rate.
- $T$ = time until payment in years.

For a *zero-coupon** that pays for example: £1 at maturity, its price today equals the **discount factor D(T)**. Therefore, zero-coupon prices can be used to calculate the spot rate. 

For a bond that has payments at different times, we can calculate it using: 

$$
PV=\sum_{i=1}^{n}\frac{C_i}{(1+s_{t_i})^{t_i}}+\frac{RP}{(1+s_T)^T}
$$

where, each payments is discounted using the spot rate for its own maturity. 


### Continuously Compounded Spot Rates

If $s_T^c$ is the continuously compounded spot rate, we can use the following formula to calculate the equivalent spot rate when interest is compounded continuously rather than annually:

$$
e^{s_T^cT}=(1+s_T)^T
$$

Therefore:

$$
s_T^c=\ln(1+s_T)
$$


### Forward Rates 

**Definition:** A **forward rate** is an interest rate agreed today for borrowing or investing money in the future. 

In this way, you could invest £1,000 for 1 year, then reinvest it for another 2 years at a rate agreed today; rather than investing money for three years. 

However, according to the no-arbitrage principal, both strategies must produce the same final amount. 

### Formula for Forward Rate 

I will define the variables for the forward rate formula. 

Let:
- $s_{n_1}$ = spot rate for maturity $n_1$.
- $s_{n_2}$ = spot rate for maturity $n_2$.
- $f_{n_1,n_2}$ = annual effective forward rate between years $n_1$ and $n_2$.
- $n_1$ = start of the future investment period.
- $n_2$ = end of the future investment period.

Then we can apply the variables to get:

$$
(1+s_{n_1})^{n_1}(1+f_{n_1,n_2})^{n_2-n_1}=(1+s_{n_2})^{n_2}
$$

We then rearrange: 

$$
f_{n_1,n_2}=
\left(
\frac{(1+s_{n_2})^{n_2}}{(1+s_{n_1})^{n_1}}
\right)^{\frac{1}{n_2-n_1}}-1
$$

This formula calculates the future interest rate, dependent on today's spot rates.

### Forward Rates Using Discount Factors 

Another way of calculating forward rates is via **discount factors**. 

It is given by the formula: 

$$
(1+f_{n_1,n_2})^{n_2-n_1}
=\frac{D(n_1)}{D(n_2)}
$$

Where, $D(n_1)$ and $D(n_2)$ are the discount factors for when the investment starts and ends. 

### Forward Rate Agreement (FRA)

**Definition**: A **forward rate agreement (FRA)** is a contract that fixes an interest rate today for borrowing money or investing money during a future period. This can ensure that the interest rate doesn't fluctuate at all. 

For example, someone could agree today on the interest rate for a loan starting in 2 years and ending in 6 years. 

Then, we can denote the agreed rate as: $f_{2,6}$. 

**Remark:** FRAs are helpful to borrowers and investors as they help reduce uncertainty about future interest rates. 

### Spot rates and Forward Rates

A spot rate gives one interest rate for the whole investment period, however forward rates give the interest rates for the individual periods. 

A long-term spot rate reflects the forward rates for the shorter periods within it (combines). 

For one-year consecutive periods, we get:

$$
(1+s_n)^n=\prod_{i=1}^{n}(1+f_{i-1,i})
$$

Where:
- $s_n$ = spot rate for n years.
- $f_{i-1,i}$ = forward rate between years i-1 and i.
- $n$ = total investment period in years.


This formula shows that investing for several years at one spot rate gives the same final amount as investing year-by-year using forward rates fixed today. 

For example, investing for three years must give the same return as investing for one year, and then reinvesting for years 2 and 3. 

$$
(1+s_3)^3=(1+s_1)(1+f_{1,2})(1+f_{2,3})
$$

The forward rate from today equals the spot rate for the same maturity: 

$$
f_{0,n}=s_n
$$

**Remark**: Spot rates describe investments starting today, while forward rates describe the interest rates fixed today for investments happening in the future. 


## My Example 

### Question 

Queen Mary's k-pop dance society has saved **£3,500** to fund a large dance competition in 3 years. The society wants to invest this money to pay for the competition and is considering two options:

- **Option 1:** Invest for **3** years at a spot rate of **5.5%** per year.
-  **Option 2:** Invest for *2** years at a spot rate of **4.2%**, then reinvest for one more year at a **forward rate** agreed today.

Calculate the **forward rate** for Year 3 and check whether both options give the **same final amount**. 

### Step 1: Calculate the final value using the 3-year spot rate

The compound interest formula is:

$$
FV=P(1+s_n)^n
$$

Where:
- $FV$ = final value of the investment.
- $P$ = initial investment (£3,500).
- $s_n$ = annual spot rate for $n$ years.
- $n$ = number of years.

We then substitute $s_3=0.055$ and $n=3$:

$$
FV=3500(1.055)^3
$$

**Step 1 Answer:**

$$
{FV=£4,109.84}
$$
 
### Step 2: Calculate the Forward Rate for Year 3:

The information we already know: 

- $s_2=0.042$ (2-year spot rate).
- $s_3=0.055$ (3-year spot rate).
- $f_{2,3}$ = unknown forward rate between Years 2 and 3.

We can use the relationship between spot rates and forward rates to get:

$$
(1+s_3)^3=(1+s_2)^2(1+f_{2,3})
$$

We then substitute the values:

$$
(1.055)^3=(1.042)^2(1+f_{2,3})
$$

We then rearrange:

$$
1+f_{2,3}=\frac{(1.055)^3}{(1.042)^2}
$$

$$
f_{2,3}=\frac{(1.055)^3}{(1.042)^2}-1
$$

To get:

$$
f_{2,3}=8.15\%
$$

### Step 3: Calculate the final value using the forward rate

First, we invest £3,500 for 2 years at the 2-year spot rate of **4.2%**:

$$
FV_2=3500(1.042)^2
$$

$$
{FV_2=£3,800.17}
$$

Now, we reinvest this amount for one more year using the forward rate we calculated in **step 2**.

We must use the unrounded value for the forward rate to ensure accuracy in our final answer: 

$$
FV_3=3500(1.042)^2(1.0814885878)
$$

$$
FV_3=£4,109.84
$$


### Step 4: Compare both Investment Options

| **Investment option** | **Final value** |
|---|---|
| 3-year spot rate of 5.5% | £4,109.84 |
| 2-year spot rate followed by 1-year forward rate | £4,109.84 |

### Conclusion 

From the table above, the example shows the **no-arbitrage** relationship between **spot rates and forward rates**. 

This means that investing for 3 years at one spot rate gives the same final amount as investing for two years and then reinvesting for another year at the forward fixed rate today. 

The university would receive **£4,109.84**, rounded to 2dp after 3 years under either option assuming all the conditions are met. 

#Solved Exercise 

## Exercise 1 - Cash-flow stream of a bond 

## Question 

Write down the cash-flow stream generated by a 3-year bond with face value **£200,000**, semi-annual coupons at **6%** per annum, and redeemable at par.

## Solution

### Step 1 - Identify key information from question

- Face value: \(F = £200,000\)
- Annual coupon rate: \(r = 6\% = 0.06\)
- Maturity: \(T = 3\) years
- Semi-annual coupons mean interest is paid every 6 months.
- Redeemable at par means the full face value (£200,000) is repaid at maturity.

### Step 2: Calculate each coupon payment 

As the coupons are paid twice a year, we divide the annual interest rate by 2: 

$$
C = \frac{r}{2} \times F
$$

We then substitute:

$$
C = \frac{0.06}{2} \times 200,000
$$

To get: 

$$
C = £6,000
$$

Therefore, the bond pays **£6,000** every 6 months. 

### Step 3: Calculate the number of payments: 

As the bond last 3 years (specified in the question), with 2 coupons each year: 

$$
N = 3 \times 2 = 6 \text{ payments}
$$

The payments occur at the following time intervals:

$$
T = 0.5,\ 1.0,\ 1.5,\ 2.0,\ 2.5,\ 3.0
$$

### Step 4: Calculate the final payment 

At the maturity (occurs at Year 3), the investor receives the final coupon and the face value as well: 

$$
Final payment = F + C
$$

$$
= 200,000 + 6,000
$$

$$
£206,000
$$

### Step 5: Write the cash-flow stream

- Year 0.5: £6,000
- Year 1.0: £6,000
- Year 1.5: £6,000
- Year 2.0: £6,000
- Year 2.5: £6,000
- Year 3.0: £206,000

### Step 6: Draw cash-flow timeline 

For a clearer visual explanation of the cash-flow stream, we can draw a cash-flow timeline: 

              £6,000  £6,000      £6,000    £6,000    £6,000       £206,000
                ↑        ↑         ↑         ↑         ↑            ↑ 
                |        |         |         |         |            |
    ------------|--------|---------|---------|---------|------------|-------------> Time
    t=0      t = 0.5   t = 1    t = 1.5.   t = 2     t = 2.5     t = 3


### Final answer 

The cash-flow stream at times: \(T = 0.5, 1.0, 1.5, 2.0, 2.5, 3.0\) is:

$$
(£6,000,\ £6,000,\ £6,000,\ £6,000,\ £6,000,\ £206,000)
$$

Therefore, the bond pays **£6,000** every 6 months, with the final-payment including the **£200,000** which is the face value. 

# Exercise 6 - Spots Rates and Forward Rates

## Question: 

Suppose the no-arbitrage price of **£1,000** zero-coupon bonds each with maturity **1 year is £931**, and the price of **1,000 zero-coupon bonds** each with maturity **3 years is £785**. Calculate:

1. The spot rates $\(s_1\)$ and $\(s_3\)$.
2. The 2-year forward rate $\(f_{1,3}\)$.

### Part 1.: Calculate the spot rates 

### Step 1: Identify the key information from the question

- 1-year bond price = £931
- 3-year bond price = £785
- Number of bonds = 1,000


For **zero-coupon** bonds, they pay no interest and the investor receives face value at maturity. 

For **spot-rate**, they are the annual interest rates for an investment starting today and ending at a specific time in the future. 

### Step 2 - Calculate the zero-coupon bond prices 

We divide the total bond prices by **1,000** to find the price of one bond paying **£1** at maturity:

For Year 1:

$$
V_1 = \frac{931}{1000} = 0.931
$$

For Year 3:

$$
V_3 = \frac{785}{1000} = 0.785
$$

Here, $\(V_1\)$ and $\(V_3\)$ represent the **discount factors for Years 1 and 3.**

### Step 3: Calculate the 1-year spot rate (denoted as: $\(s_1\)$):

The zero-coupon pricing formula is: 

The zero-coupon bond pricing formula is (already covered in summary notes):

$$
V_n = \frac{1}{(1+s_n)^n}
$$

Where:

- $\(V_n\)$ = present value of £1 received in \(n\) years
- $\(s_n\)$ = annual spot rate for \(n\) years
- $\(n\)$ = number of years until maturity

We calculate it for Year 1 $s_1$:

$$
V_1 = \frac{1}{1+s_1}
$$

We then substitute \(V_1 = 0.931\):

$$
0.931 = \frac{1}{1+s_1}
$$

We then rearrange to make \(s_1\) the subject:

$$
1+s_1 = \frac{1}{0.931}
$$

We then subtract 1:

$$
s_1 = \frac{1}{0.931}-1
$$

To get an answer of approximately: 

$$
s_1 \approx 0.0741
$$

### Step 4: We calculate the 3-year spot rate (denoted as: $\(s_3\))$:

We do the same, but for year 3 instead i.e use the same formula and variables to carry out the calculation: 

$$
V_3 = \frac{1}{(1+s_3)^3}
$$

We then substitute \(V_3 = 0.785\):

$$
0.785 = \frac{1}{(1+s_3)^3}
$$

We then rearrange:

$$
(1+s_3)^3 = \frac{1}{0.785}
$$

We then take the cube root of both sides:

$$
1+s_3 = \left(\frac{1}{0.785}\right)^{1/3}
$$

We then subtract 1:

$$
s_3 = \frac{1}{0.785^{1/3}}-1
$$

$$
s_3 \approx 0.0841
$$

### Final answer part 1. 

$$
s_1 = 7.4\%, \qquad s_3 = 8.4\%
$$


### Part 2.: Calculate the 2-Year Forward Rate 

### Step 1: Identify key information from the question 

The forward rate (denoted as $\(f_{1,3}\)$) is the annual interest rate fixed today for the investment that: 

- Starts in Year 1
- Ends in Year 3
- Last $\(3-1=2\)$ years.

This has been gathered from the information provided in the question. We are tailoring our knowledge about forward rates to our question. 

### Step 2: Write down the forward rate formula

The forward rate formula using discount factors is:

$$
(1+f_{n_1,n_2})^{n_2-n_1} = \frac{V_{n_1}}{V_{n_2}}
$$



Where:

- $\(f_{n_1,n_2}\)$ = annual forward interest rate
- $\(n_1\)$ = year the investment starts (t=1)
- $\(n_2\)$ = year the investment ends (t=3)
- $\(V_{n_1}\)$ = discount factor at the start
- $\(V_{n_2}\)$ = discount factor at the end

We substitute the values from our question: 

$$
(1+f_{1,3})^{3-1} = \frac{V_1}{V_3}
$$

We then simplify:

$$
(1+f_{1,3})^2 = \frac{V_1}{V_3}
$$

### Step 3: Substitute the discount factors

From the calculations done in **Part 1** we have: 

$$
V_1 = 0.931, \qquad V_3 = 0.785
$$

Therefore, we can use those values to substitute into the equation for the forward rate:

$$
(1+f_{1,3})^2 = \frac{0.931}{0.785}
$$

To get:

$$
(1+f_{1,3})^2 \approx 1.186
$$

### Step 4: Find the forward rate

We then rearrange the equation to find the forward rate:

We take the square root of both sides:

$$
1+f_{1,3} = \sqrt{1.186}
$$

We then subtract 1:

$$
f_{1,3} = \sqrt{1.186}-1
$$

**To get an answer of:** 

$$
f_{1,3} \approx 0.089
$$

### Final Answer Part 2: 

$$
f_{1,3} = 8.9\%
$$

This means an annual forward interest rate of approximately 8.9%, rounded to 1dp, can be fixed today for a 2-year old investment starting in Year 1 and ending in Year 3.

## Spreadsheet 

[Download the Week 4 Bond Price and Yield Calculator](../../spreadsheets/04-Bonds.xlsx)

### What the Spreadsheet Does 

This spreadsheet models a real-life scenario to explain how bonds work. In this scenario, a company borrows **£1,000** from an investor by selling a bond. The investor receives **5%** interest (which is £50) each year for 4 years. After 4 years, the company has to pay back the original amount it borrowed (£1,000). 

The spreadsheet can help the student calculate the **bond price** (how much the bond is worth during today's time) and **yield to maturity** (the return the investor would earn if they bought the bond at its current price and held it until the full amount was repaid). The student can also see how changing interest rates affect the bond's price. 


### How To Use Spreadsheet 

I highlighted the cells in **light blue**, which can be edited by the student: 

- **C6-Face Value (£):** You can change how much money the investor gets back at the end of the time period.
- **C7 - Annual Coupon Rate (%):** You can change how much interest the investor receives every year.
- **C8 - Years to Maturity (years):** You can change the duration of the bond (how long it lasts).
- **C9 - Market Yield (%):** You change the interest rate which is used to calculate how much the bond is worth today.
- **C24 - Market Bond Price (£):** You can change the price for the bond to find out how much return an investor could get.

### What the Results Mean 

1. **Bond Cash Flows**: It shows you how much interest you receive each year and when you get your original £1,000 back. It also shows you how much each payment is worth today.
2. **Bond Results**: It shows you the yearly interest payment and how much the bond is worth today. It also looks at whether the bond is selling at **premium** (more than £1,000), **discount** (less than £1,000) or at **par** (exactly £1,000).
3. **Yield from Market Price**: It shows you the bond's price compared to the price the student enters in the spreadsheet. We use the Excel function: **Goal Seek** to find the yield that makes the two prices equal.
4. **Bond Price Sensitivity**: It shows how the bond's price changes when market yields change. It looks at whether the price increases or decreases.
5. **Bond Price Vs Market Yield Graph**: It is a downward -sloping curve. This graph shows the relationship between market yields and bond prices:
   - When market yields increase, bond prices fall.
   - When market yields decrease, bond prices rise.
 The curve is not a straight line, as the relationship between the two variables are not linear: bond prices do not change at a constant rate.

### Spreadsheet Exercises 

### Change Market Yield 

1. Change **C9** from **6% to 4%**:
   - **Expected Result:** The bond price should increases from **£965.35 to £1,036.30**
2. Change **C9 to 8%**:
   - **Expected Result:** The bond price should decrease to around **£900.64**


### Change Coupon Rate
3. Change **C7** from **5% to 7%**:
   - **Expected Result:** The yearly interest payments and bond price increases

### Finding Yield from Bond Price 
4. Change **C24** from **£950**. Use Excel command **Goal Seek** and set price difference in **C26** to 0 by changing **market yield in C9**.
   - **Expected Result:** You will get a yield of around **6.46&**
  
  



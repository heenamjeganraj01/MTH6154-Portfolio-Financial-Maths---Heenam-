# 3. Immunisation of Assets and Liabilities

## Summary

[Back to contents](../README.md)

### Measuring the Effect of Changing Interest Rates

**Immunisation** is a method used to reduce financial risk when interest rates change. 
For example, a company may receive money from investing, like **assets**. However, they also owe money in the future, which are **liabilities**. In order for the company to suffer no loss, we need to aim to ensure that its assets can still cover these payments if interest rates change. 

#### Present Value of Cash Flows

The **present value (PV)** tells us how much future payments are worth today.

Let $C_i$ be the payment received at time $t_i$, and $r$ the continuously compounded interest rate. Then:

$$
V(r)=\sum_{i=1}^{n}C_i e^{-rt_i}
$$

Here, $e^{-rt_i}$ is the discount factor, $V(r)$ is the total present value of all future payments, $C_i e^{-rt_i}$ is the payment received at time $t$, and $n$ is the total number of future payments.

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

**Important Fact:** Duration can change as the interest rates change so some future payments can become worth more or less compared to other payments today. However, a condition that always remains is: $$\nu = \tau$$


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

### Redington Immunisation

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

### Immunisation applied to real-world scenario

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

### Immunisation with Annual Compounding

Up until now, we have looked at examples where we assumed interest is compounded continuously. However, this might not always be the case. If interest is compounded **annually**, the formula can change:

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


## My Example: Funding an Artist

An art festival gallery must pay **£10,000 in 3 years** to book a famous artist. The company wants to invest in bonds today so that small changes in interest rates do not prevent it from making this payment.

The continuously compounded interest rate is **5% per year**.

The company invests in two zero-coupon bonds:

- **Bond A:** Pays approximately £4,524 in Year 1.
- **Bond B:** Pays approximately £5,525 in Year 5.

We want to check whether these bonds can protect the company against small interest rate changes using **Redington immunisation**.

### Step 1: Draw the Cash-Flow Timeline

                   ↑                                            ↑
                £4,524                                        £5,525
                   |                                            |
    ---------------|----------|----------|-------------|--------|--> Time
         |         |          |          |             |
        t = 0    t = 1      t = 2        ↓           t = 4    t = 5
                                      10,000 
                                      t = 3
         
       


Positive cash flows represent money received from the bonds (indicated by the upwards arrow at t=1 and t=5), and negative cash flows represent payment owed to the artist (indicated by the downwards arrow at t=3). 

### Step 2: Calculate the Present Value of the Liability

Under continuous compounding, the formula is:

$$
V(r)=Ce^{-rt}
$$

where:

- $C$ = future payment
- $r$ = interest rate
- $t$ = time until payment

Substituting $C=10,000$, $r=0.05$ and $t=3$:

$$
V_L=10,000e^{-0.05(3)}
$$

$$
V_L=10,000e^{-0.15}
$$

$$
V_L= \text{£}8,607.08
$$

The company needs **£8,607.08 today** to cover its future payment.

### Step 3: Check the First Redington Immunisation** 

The first Redington condition requires:

$$
V_A(r_0)=V_L(r_0)
$$

Above we declare: $V_A$ is the present value of assets, $V_L$ is the present value of liabilities, and $r_0$ is the initial interest rate.

We calculate the present value of each bond.

**Bond A:**

$$
PV_1=4524e^{-0.05(1)}
$$

$$
PV_1=\text{£}4,303.36
$$

**Bond B:**

$$
PV_2=5525e^{-0.05(5)}
$$

$$
PV_2=\text{£}4,302.87
$$

We add both present values:

$$
V_A=PV_1+PV_2
$$

$$
V_A=\text{£}8,606.24
$$

We compare the assets and liabilities:

$$
V_A-V_L=8,606.24-8,607.08
$$

$$
V_A-V_L=-\text{£}0.84
$$

Therefore, the calculations show the assets are worth **£0.84 less than the liabilities**.

Hence, the first condition is nearly satisfied. The first condition of Redington Immunisation states the following: 

$$
V_A(r_0)=V_L(r_0)
$$

As it is **£0.84** less, the first condition is almost met. 

### Step 4: Check the Second Redington Condition

Under continuous compounding, duration is:

$$
\tau=\frac{\sum_{i=1}^{n}t_iC_ie^{-rt_i}}{V(r)}
$$

where:

- $t_i$ = time of payment $i$
- $C_i$ = cash flow received at time $t_i$
- $n$ = total number of payments

**Asset duration:**

$$
\tau_A=\frac{1(4303.36)+5(4302.87)}{8606.24}
$$

$$
\tau_A\approx3.00\text{ years}
$$

**Liability duration:**

The company makes one payment in Year 3.

Therefore:

$$
\tau_L=3.00\text{ years}
$$

Comparing them both:

$$
\tau_A\approx\tau_L
$$

This shows us that the second condition is approximately met. In our example, both durations are approximately **3 years**. 

### Step 5: Check the Third Redington Condition**

Under continuous compounding, convexity is:

$$
c=\frac{\sum_{i=1}^{n}t_i^2C_ie^{-rt_i}}{V(r)}
$$

**Asset convexity:**

$$
c_A=\frac{1^2(4303.36)+5^2(4302.87)}{8606.24}
$$

$$
c_A\approx13.00
$$

**Liability convexity:**

As the liability is a single payment in Year 3:

$$
c_L=3^2
$$

$$
c_L=9.00
$$

Comparing:

$$
c_A>c_L
$$

$$
13.00>9.00
$$

**Therefore, the third condition is satisfied.**
This shows us that assets have higher convexity than the liabilities, which helps us protect them against the fluctuations in the interest rate.

### Conclusion 

From the calculations above, we can conclude that the company almost satisfies the first two Redington immunisation conditions, as the present values and durations are very close but not exactly equal. The third condition is satisfied because asset convexity (13.00) is greater than liability convexity (9.00). Therefore, the company is close to achieving immunisation, but its assets are not fully protected against small interest rate changes. 


# Solved Exercises 

## Exercise 2 - Present Value, Duration, Effective Duration and Convexity

Suppose the nominal interest rate is **4% per year, continuously compounded**.

Calculate the 
- **present value**
- **duration**
- **effective duration**
- **convexity**

of the following cash-flow streams:

**(a)** An investment that pays £1,000 at the end of Year 2 and £500 at the end of Year 3.

**(b)** A liability that requires payments of £1,500 at the end of both Years 3 and 4.

## (a) Investment paying £1,000 in Year 2 and £500 in Year 3

### Step 1: Calculate Present Value

The present value formula is:

$$
PV = \sum_{i=1}^{n} C_i e^{-rt_i}
$$

We then substitute the cash flows and interest rate:

$$
PV = 1000e^{-0.04(2)} + 500e^{-0.04(3)}
$$

$$
PV = 1000e^{-0.08} + 500e^{-0.12}
$$

$$
PV = 923.12 + 443.46
$$

$$
{PV \approx \text{£}1,370}
$$

### Step 2: Calculate Duration

$$
\tau = \frac{\sum_{i=1}^{n} t_i C_i e^{-rt_i}}{PV}
$$

Substituting:

$$
\tau = \frac{2(1000e^{-0.08}) + 3(500e^{-0.12})}{PV}
$$

$$
\tau = \frac{2(923.12) + 3(443.46)}{1366.58}
$$

$$
\tau = \frac{3176.62}{1366.58}
$$

$$
{\tau \approx 2.32 \text{ years}}
$$

### Step 3: Calculate Effective Duration

With continuous compounding, effective duration equals duration.

$$
\nu = \tau
$$

$$
{\nu \approx 2.32 \text{ years}}
$$

### Step 4: Calculate Convexity

Convexity uses the squared payment times:

$$
c = \frac{\sum_{i=1}^{n} t_i^2 C_i e^{-rt_i}}{PV}
$$

We then substitute:

$$
c = \frac{2^2(1000e^{-0.08}) + 3^2(500e^{-0.12})}{PV}
$$

$$
c = \frac{4(923.12) + 9(443.46)}{1366.58}
$$

$$
c = \frac{7683.64}{1366.58}
$$

$$
{c \approx 5.62}
$$

**Final Answers for Investment A:**
- Present Value: **£1,370**
- Duration: **2.32 years**
- Effective Duration: **2.32 years**
- Convexity: **5.62**

## (b) Liability requiring £1,500 in Years 3 and 4

### Step 1: Calculate Present Value

Discount both future payments back to today:

$$
PV = 1500e^{-0.04(3)} + 1500e^{-0.04(4)}
$$

$$
PV = 1500e^{-0.12} + 1500e^{-0.16}
$$

$$
PV = 1330.38 + 1278.22
$$

$$
{PV \approx \text{£}2,610}
$$

### Step 2: Calculate Duration

Multiply each discounted payment by the year in which it occurs.

$$
\tau = \frac{3(1500e^{-0.12}) + 4(1500e^{-0.16})}{PV}
$$

We then substitute:

$$
\tau = \frac{3(1330.38) + 4(1278.22)}{2608.60}
$$

$$
\tau = \frac{9104.02}{2608.60}
$$

$$
{\tau \approx 3.49 \text{ years}}
$$

### Step 3: Calculate Effective Duration

We set interest as continuously compounded:

$$
\nu = \tau
$$

$$
{\nu \approx 3.49 \text{ years}}
$$

### Step 4: Calculate Convexity

Square each payment time and multiply by its discounted cash flow.

$$
c = \frac{3^2(1500e^{-0.12}) + 4^2(1500e^{-0.16})}{PV}
$$

$$
c = \frac{9(1330.38) + 16(1278.22)}{2608.60}
$$

$$
c = \frac{32424.94}{2608.60}
$$

$$
{c \approx 12.4}
$$

**Final Answers for Investment B:**

- Present Value: **£2,610**
- Duration: **3.49 years**
- Effective Duration: **3.49 years**
- Convexity: **12.4**


## Exercise 3 – Redington Immunisation of a Pension Fund

A pension fund must pay **£20 million in 10 years** and **£40 million in 15 years**.

Its assets consist of a **25-year zero-coupon bond** paying £P million and **£Q million held in the bank**. The interest rate is **7% per year, continuously compounded**.

**1.** Find the values of P and Q needed to achieve first-order immunisation by matching present values and durations.

**2.** Check whether these values also achieve Redington immunisation by comparing convexities.

**3.** Explain why first-order immunisation would not be possible if the fund used 5-year zero-coupon bonds instead.

### Part 1. : Find P and Q for First-Order Immunisation

#### Step 1: Calculate the Present Value of Liabilities

With continuous compounding interest rate (as given in the question), the discount factor is:

$$
\beta=e^{-0.07}
$$

Therefore, present value of liabilities is given by:

$$
V_L=20\beta^{10}+40\beta^{15}
$$

We then substitute:

$$
V_L=20e^{-0.07(10)}+40e^{-0.07(15)}
$$

$$
V_L=9.93+14.00
$$

$$
{V_L\approx23.9\text{ million}}
$$

This is the amount the pension fund needs in today's time to cover its future payments.

#### Step 2: Calculate the Duration of Liabilities

As covered in our lecture notes, the **duration** is given by the formula:

$$
\tau_L=\frac{10(20\beta^{10})+15(40\beta^{15})}{V_L}
$$

We then substitute:

$$
\tau_L=\frac{10(9.93)+15(14.00)}{23.93}
$$

$$
\tau_L\approx\frac{309.28}{23.93}
$$

$$
{\tau_L\approx12.9\text{ years}}
$$

#### Step 3: Check the First Redington Condition – Matching Present Values

The first **Redington condition** requires:

$$
V_A=V_L
$$

As given in the question, the assets consist of money held in the bank (Q) and a bond paying P in 25 years.

Therefore:

$$
V_A=Q+P\beta^{25}
$$

We then match the present values:

$$
Q+P\beta^{25}=23.93
$$

#### Step 4: Check the Second Redington Condition - Match the Durations

The second **Redington condition** requires:

$$
\tau_A=\tau_L
$$

The bank deposit has duration 0, while the bond has duration 25 years.

Therefore:

$$
\tau_A=\frac{0(Q)+25P\beta^{25}}{V_A}
$$

Since the present values and durations must match:

$$
\frac{25P\beta^{25}}{23.93}=12.92
$$

We then rearrange:

$$
25P\beta^{25}=12.92(23.93)
$$

It is important to use unrounded values when calculating to get an accurate answer:

$$
25P\beta^{25}\approx309.28
$$

$$
P=\frac{309.28}{25\beta^{25}}
$$

As:

$$
\beta^{25}=e^{-1.75}
$$

We get:

$$
{P\approx71.1\text{ million}}
$$


We can now calculate Q using the first Redington condition: 

$$
Q=V_L-P\beta^{25}
$$

$$
Q=23.93-71.19e^{-1.75}
$$

$$
{Q\approx11.5\text{ million}}
$$

### Part 2.: Check Redington Immunity using Convexity 

#### Step 5: We calculate the convexity of assets 

As per the third Redington Immunisation condition, we need the formula: 

$$
c_A\geq c_L
$$

As defined in the question, we are using continuous compounding interest. Therefore, the formula becomes: 

$$
c=\frac{\sum t_i^2C_i\beta^{t_i}}{V}
$$

We then calculate it for the assets: 

$$
c_A=\frac{0^2Q+25^2P\beta^{25}}{V_A}
$$

$$
c_A=\frac{625P\beta^{25}}{23.93}
$$

Again, we must use unrounded values to get a more accurate answer: 

$$
c_A\approx\frac{625(12.37)}{23.93}
$$

$$
{c_A\approx323.12}
$$

#### Step 6: We then calculate the Convexity for Liabilities 

$$
c_L=\frac{10^2(20\beta^{10})+15^2(40\beta^{15})}{V_L}
$$

We then substitute: 

$$
c_L=\frac{100(9.93)+225(14.00)}{23.93}
$$

We use unrounded values to ensure accuracy: 

$$
{c_L\approx173.12}
$$

#### Step 7: Make a comparison 

As Redington Immunisation requires:

$$
c_A\geq c_L
$$

From the following calculations for the assets and liabilities, we can compare our findings: 

$$
323.12>173.12
$$

On the other hand we have:

$$
\frac{c_A}{c_L}\approx1.87>1
$$

This suggests that the third **Redington** condition is met, meaning that Redington Immunisation is achieved. 

### Part 3: What if the Fund Used 5-Year Bonds Instead? 

If the pension fund used 5-year zero-coupon bonds instead of 25-year bonds, the following would happen: 

- The bank deposit would have a duration of **0** years.
- The bonds would have a duration of **5** years.
- The liabilities would have a duration of approximately **≥10** years

This means that the asset duration and liability duration are not matching (equal). As **5** is less than **≥10** years. 

Therefore, this means that **first-order immunisation** would not be met, because the durations are different and not equal. 

### Conclusion 

Therefore, from the worked-steps above, the pension fund achieves **Redington Immunisation** using the 25-year old zero-coupon bonds and bank deposits because the present values and durations match, and asset convexity > liability convexity. 

However, if we replace the 25 year-old bonds with 5 year-old bonds it would make the duration matching of the liability and asset impossible. This means **first-order immunisation** cannot be fulfilled. 





To conclude, first-order immunisation is achieved by using **£71.2 million in future bond payments** and **£11.6** million in the bank. 


## Spreadsheet

[Open Week 3 Spreadsheet](../spreadsheets/03-Immunisation.xlsx)

### What the Spreadsheet Does 

The spreadsheets allow you to model a real-life scenario. A company needs to pay £10,000 in 5 years. The company also has investments that pay money in Years 3 and 7 to help cover this cost. 

By using this spreadsheet, the student can calculate the **present value (PV)**, **duration**, and **convexity** of the investments and the future payment. Then, the spreadsheet checks whether these investments can protect the company and still cover the cost against small changes in the interest rates. 

### How to use the Spreadsheet 

The cells highlighted in **light blue** are the cells the student can edit:


- **C6 – Annual Interest Rate (%):** You can change the interest rate to see how it affects present value of the future payments 
- **C7 – Liability Amount (£):** You can change the future payment the company has to make (i.e originally it is £10,000) 
- **C8 – Liability Due (Years):** You can change the liability due date
- **C14:C20 – Asset Cash Flows (£):** You can change the value or amount of investment payments from years 1-7.


### What the Results Mean 

- **Asset Results:** Shows the value, duration and convexity of the company's investments
- **Liability Results:** Shows the value, duration and convexity of the company's future payment.
- **Immunisation Validation:** Checks if the investments can cover the future payment when interest rates fluctuate slightly.

You can change the annual interest rates to observe how the present values of assets and liabilities change. 

You can change the Year 3 investment payment and observe how the asset duration changes and check whether immunisation is still validated.  

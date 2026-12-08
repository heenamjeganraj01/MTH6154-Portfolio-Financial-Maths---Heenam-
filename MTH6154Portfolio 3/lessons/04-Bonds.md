# 4. Bonds Pricing and Interest Rates 

## Bonds 

**Key Definition:** A **bond** is a loan made by an investor to a government or company. In return, the investor receives regular payments (interest accounted for) called **coupons**, followed by a final repayment when the bond matures. 

Some important definitions: 

- **Issue Price:** The amount paid for when the bond is first sold.
- **Face Value (F):** The stated value of a bond, this amount is usually used to calculate coupons.
- **Maturity (T):** The time when the bond expires.
- **Coupons (C):** The regular interest payment to the investor.
- **Coupon rate (c):** The annual interest rate applied to the stated value of the bond.
- **Redemption payment (RP):** The amount repaid at maturity, may differ from the face value.
- **Zero-coupon bond:** A bond that pays no coupons, only a payment at maturity date.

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


  
- 






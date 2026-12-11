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

We can also use the **variance** to measure how the final value obtained might differ from its average (expected value): 






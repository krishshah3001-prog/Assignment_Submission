# Black-Scholes Assignment: Written Answers

**Name: Jacob Soby Madathil**

Write your answers under each question, replacing the *(write here)* line. The coding is in `black_scholes_assignment.ipynb`.

**Guidelines**
- Answer in your own words, 2 to 5 sentences unless the question says otherwise.
- Use actual numbers and plots from your notebook as evidence wherever you can.
- Commit this file and your completed notebook (with outputs saved) to your repository.

---

## Part 1: The pricer

### Q1. Put-call parity
For European options, C − P = S − K·e^(−rT). Why must this hold? Hint: think about what you own if you buy a call and sell a put with the same strike and expiry.

**Your answer:**

At expiry I will end up buying the stock for K, whatever its price is. I can get the same result today by buying the stock and borrowing K·e^(−rT), which I repay as K at expiry. Both give the same payoff, S_T − K, so they must cost the same today.

---

## Part 2: How price reacts to each input

### Q2. Straight line or curve
In your price-vs-volatility and price-vs-time plots, which curve is close to a straight line and which is curved? What does the time plot tell you about how an option's value decays as expiry approaches?

**Your answer:**

The price-vs-volatility plot is almost a straight line while the price-vs-time plot is curved. It is steepest near expiry, which means an option loses value faster as expiry gets close.

### Q3. Delta
What does a call delta near 0 mean, and what does a delta near 1 mean? How would you use delta to hedge a position of 100 calls?

**Your answer:**

A delta near 0 means the call price almost doesn't move when the stock moves, normally because it is far out of the money. A delta near 1 means the call moves almost exactly along with the stock, because it is deep in-the-money. If I own 100 calls, I can hedge by short selling 100 × delta shares. For example, with delta 0.58 I would short about 58 shares.

---

## Part 3: Implied volatility and the smile

### Q4. The shape of the smile
Black-Scholes assumes one constant volatility, so implied volatility would plot as a flat line. What shape did you see in your chart instead? Give one reason why traders might pay more for options on one side of the market than the other.

**Your answer:**

My chart was not flat, rather, it showed a smile. One reason is that many investors fear a market crash and buy low-strike puts as insurance. This pushes up their price, and because of put-call parity the low-strike calls show the higher implied volatility too.

---

## Part 4: Was VIX a fair price for risk?

### Q5. The key question
On average, did VIX overstate or understate the volatility that actually happened? Did selling the straddle earn a premium over the years? Does the worst month change how you feel about the strategy? Quote your average premium, average payoff, win rate and worst month.

**Your answer:**

On average VIX overstated volatility, the average VIX/100 was 0.1684 and the average realized volatility was 0.1413 while the average premium was 3.89% and the average payoff was 3.44%, so selling the straddle made 0.45% per month on average, with a win rate of 65.6%. The worst month was 26th Feb, 2020, with a loss of 21.63%. This matters because one bad month can wipe out many months of small gains, so the strategy is riskier than the win rate suggests.

### Q6. Shaky assumptions
Name two Black-Scholes assumptions that this experiment shows to be shaky. Point to specific evidence in your plots for each one.

**Your answer:**

First, volatility is not constant as the VIX vs realized volatility plot shows large spikes. Second, the market sometimes jumps.

---

## Extension (optional)

### Q7. What you tested
If you did an extension (a different strategy, a before-and-after-2021 split, or different strikes), describe what you tested and what you found. Include at least one number from your results.

**Your answer:**

I did not do the extension.

---

## Final write-up (about one page)

### Q8. Where did Black-Scholes work, and where didn't it?
Draw on your results from Parts 2 to 4. A strong answer uses numbers from your own results and names the specific assumptions that broke.

**Your answer:**

Black-Scholes worked well as a basic pricing tool. My call price matched the slide example (4.58), put-call parity held for all three test cases, and numerical delta matched N(d1) (both about 0.5841). It also behaved sensibly. the price rose with spot, volatility and time to expiry.

It worked less well against real markets. The model assumes one constant volatility, but my implied volatility chart was not flat. Volatility also changed a lot over time, as the VIX vs realized volatility plot shows.

Overall, Black-Scholes is a useful common language for quoting option prices, but its assumptions of constant volatility and no jumps do not hold in real markets. The test also ignores trading costs and hedging.

# Black-Scholes Assignment: Written Answers
 
**Name:** Swaraj Nitin Birje
 
Write your answers under each question, replacing the *(write here)* line. The coding is in `assignment_1.ipynb`.
 
**Guidelines**
- Answer in your own words, 2 to 5 sentences unless the question says otherwise.
- Use actual numbers and plots from your notebook as evidence wherever you can.
- Commit this file and your completed notebook (with outputs saved) to your repository.
 
---
 
## Part 1: The pricer
 
### Q1. Put-call parity
For European options, C − P = S − K·e^(−rT). Why must this hold? Hint: think about what you own if you buy a call and sell a put with the same strike and expiry.
 
**Your answer:**
 
A long call plus a short put means I buy the stock at K at expiry no matter what. That equals owning the stock and owing K later, worth S − K·e^(−rT) today. Any price gap would be risk-free profit.
 
---
 
## Part 2: How price reacts to each input
 
### Q2. Straight line or curve
In your price-vs-volatility and price-vs-time plots, which curve is close to a straight line and which is curved? What does the time plot tell you about how an option's value decays as expiry approaches?
 
**Your answer:**
 
Price vs volatility is almost a straight line, while price vs time is curved. Value decays slowly far from expiry and much faster close to it.
 
### Q3. Delta
What does a call delta near 0 mean, and what does a delta near 1 mean? How would you use delta to hedge a position of 100 calls?
 
**Your answer:**
 
Delta near 0 means the call barely reacts to the stock, and near 1 means it moves almost one for one. To hedge 100 calls, I would short 100 × delta shares and rebalance as delta changes.
 
---
 
## Part 3: Implied volatility and the smile
 
### Q4. The shape of the smile
Black-Scholes assumes one constant volatility, so implied volatility would plot as a flat line. What shape did you see in your chart instead? Give one reason why traders might pay more for options on one side of the market than the other.
 
**Your answer:**
 
It was not flat. IV was highest at low strikes, lowest a bit above spot, and rose again at higher strikes. Traders likely pay more for low strikes as crash protection.
 
---
 
## Part 4: Was VIX a fair price for risk?
 
### Q5. The key question
On average, did VIX overstate or understate the volatility that actually happened? Did selling the straddle earn a premium over the years? Does the worst month change how you feel about the strategy? Quote your average premium, average payoff, win rate and worst month.
 
**Your answer:**
 
VIX was usually above realized volatility, except in shocks. The average premium was about 3.2%, average payoff 3.5%, average P&L about −0.35% and win rate about 52%. Selling did not earn a premium overall, and the worst month (starting 26 Feb 2020, about −22%) shows how risky it is.
 
### Q6. Shaky assumptions
Name two Black-Scholes assumptions that this experiment shows to be shaky. Point to specific evidence in your plots for each one.
 
**Your answer:**
 
**Constant volatility:** IV changes across strikes, and realized volatility changes a lot over time.
 
**No sudden jumps:** in the COVID month, volatility spiked and the straddle had a very large loss.
 
---
 
## Extension (optional)
 
### Q7. What you tested
If you did an extension (a different strategy, a before-and-after-2021 split, or different strikes), describe what you tested and what you found. Include at least one number from your results.
 
**Your answer:**
 
-
 
---
 
## Final write-up (about one page)
 
### Q8. Where did Black-Scholes work, and where didn't it?
Draw on your results from Parts 2 to 4. A strong answer uses numbers from your own results and names the specific assumptions that broke.
 
**Your answer:**
 
Black-Scholes worked well as a pricing tool. Put-call parity matched in all three of my tests, including in-the-money and out-of-the-money cases, and the solver got back the 25% volatility used to create the price. The price also reacted sensibly to each input: the call rose with the stock price, volatility and time to expiry. Delta was also useful, because it shows how much the option moves with the stock and how to hedge it. The biggest problem is the assumption of constant volatility. If it were true, the IV chart would be a flat line, but IV changed with the strike and was higher for low strikes. This suggests the market sees a bigger risk of a fall than the model does. Realized volatility also changed a lot over time, staying low in calm periods and jumping sharply during COVID. The model also assumes prices move smoothly with no sudden jumps. The month starting 26 Feb 2020 shows this is not realistic, as the straddle lost about 22% in one trade. A loss that large can cancel out the gains from many normal months.
 
VIX was usually higher than realized volatility, so options often looked expensive. Even so, selling the straddle every month lost money overall in my backtest, even though it won slightly more than half the time. This shows that win rate alone is misleading, because the size of the losses matters too. The backtest also ignores transaction costs and margin, so real results would likely be worse. I would use Black-Scholes to price and compare options, especially through implied volatility. I would not rely on it alone to measure risk, because its assumptions break down exactly when markets become extreme.
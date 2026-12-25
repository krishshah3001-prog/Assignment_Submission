# Black-Scholes Assignment: Written Answers

**Name: Sahul Choudhary**

Write your answers under each question, replacing the *(write here)* line. The coding is in `black_scholes_assignment.ipynb`.

**Guidelines**
- Answer in your own words, 2 to 5 sentences unless the question says otherwise.
- Use actual numbers and plots from your notebook as evidence wherever you can.
- Commit this file and your completed notebook (with outputs saved) to your repository.

---

## Part 1: The pricer

### Q1. Put-call parity
For European options, $C - P = S - K e^{-rT}$. Why must this hold? Hint: think about what you own if you buy a call and sell a put with the same strike and expiry.

**Your answer:**

Buying a European call and selling a European put with the same strike $K$ and expiry $T$ costs $C - P$ today and guarantees a payoff of $S_T - K$ at expiry regardless of whether $S_T$ finishes above or below $K$ (if $S_T > K$, the call pays $S_T - K$ and the put expires worthless; if $S_T \le K$, the call expires worthless and the short put loses $K - S_T$). You can replicate that exact same payoff of $S_T - K$ by buying the underlying asset today for $S$ and borrowing the present value of the strike, $K e^{-rT}$, which grows to $K$ at expiry—for a net upfront cost of $S - K e^{-rT}$. By no-arbitrage, two portfolios with identical payoffs in every state must have the same price today, so $C - P = S - K e^{-rT}$ (otherwise, buying the cheaper portfolio and selling the more expensive one yields risk-free profit).

---

## Part 2: How price reacts to each input

### Q2. Straight line or curve
In your price-vs-volatility and price-vs-time plots, which curve is close to a straight line and which is curved? What does the time plot tell you about how an option's value decays as expiry approaches?

**Your answer:**

For an at-the-money call ($S = K = 100$, $r = 0.065$), the **price-vs-volatility** plot is very close to a straight line, rising almost linearly from about $2.00$ at $\sigma = 0.05$ to $12.65$ at $\sigma = 0.60$. In contrast, the **price-vs-time** plot is noticeably concave (curved), rising steeply from roughly $0.83$ at $T = 0.01$ and flattening out toward $11.26$ at $T = 1.0$, because an ATM option's time value scales roughly with $\sqrt{T}$. Reading the time plot from right to left shows that time decay (theta) is not constant—an option loses value slowly when expiry is far away, but the decay accelerates sharply in the final weeks before expiration.

### Q3. Delta
What does a call delta near 0 mean, and what does a delta near 1 mean? How would you use delta to hedge a position of 100 calls?

**Your answer:**

A call delta near $0$ (seen on the left side of my delta-vs-$S$ plot around $S = 70$) means the option is deep out-of-the-money, unlikely to finish in-the-money, and barely reacts to small moves in the underlying stock. A delta near $1$ (around $S = 130$) means the option is deep in-the-money and moves almost one-for-one with the stock. At $S = K = 100$ ($T = 0.25$, $r = 0.065$, $\sigma = 0.20$), my analytical and numerical deltas both gave $\Delta \approx 0.5841$, so to delta-hedge a long position of $100$ calls you would short $100 \times 0.5841 \approx 58.41$ shares of the underlying stock (and rebalance as $S$ changes).

---

## Part 3: Implied volatility and the smile

### Q4. The shape of the smile
Black-Scholes assumes one constant volatility, so implied volatility would plot as a flat line. What shape did you see in your chart instead? Give one reason why traders might pay more for options on one side of the market than the other.

**Your answer:**

Instead of a flat horizontal line, my implied volatility chart shows a clear downward-sloping **volatility skew**, falling from $21.0\%$ at the low strike ($K = 85$) through $18.0\%$ at the spot price ($K = 100$) down to $15.0\%$ at the high strike ($K = 115$). In real equity index markets like Nifty, this skew arises largely from crash fear: institutional investors heavily bid up out-of-the-money puts (low strikes) as portfolio insurance against sudden market drops. Because put-call parity links call and put prices at the same strike, higher demand for downside puts pushes implied volatility up on the low-strike side of the chain relative to high strikes.

---

## Part 4: Was VIX a fair price for risk?

### Q5. The key question
On average, did VIX overstate or understate the volatility that actually happened? Did selling the straddle earn a premium over the years? Does the worst month change how you feel about the strategy? Quote your average premium, average payoff, win rate and worst month.

**Your answer:**

Across the $128$ monthly trades from $2015$ to $2025$, India VIX overstated realized volatility on average, which allowed the short straddle seller to earn a consistent volatility risk premium. The **average premium** collected was $3.89\%$ of $S_0$ against an **average payoff** of $3.44\%$ of $S_0$, yielding a positive average seller P&L of $+0.45\%$ per month with a **$65.6\%$ win rate**. However, the **worst month**—the trade entered on **2020-02-26**, which lost **$-21.63\%$** of $S_0$ during the COVID-19 crash—shows how dangerous an unhedged short straddle is: a single extreme tail event wiped out years of steady gains in one month.

### Q6. Shaky assumptions
Name two Black-Scholes assumptions that this experiment shows to be shaky. Point to specific evidence in your plots for each one.

**Your answer:**

1. **Constant volatility:** Black-Scholes assumes volatility is fixed over time and across strikes, yet the **India VIX vs. Realized Volatility** plot shows volatility fluctuating wildly—sitting near $0.10\text{--}0.20$ in calm years and spiking above $0.50\text{--}0.60$ in early $2020$—while Part 3 showed IV varying across strikes ($21\%$ to $15\%$).
2. **Normally distributed log-returns (no fat tails or jumps):** Under a normal distribution, extreme moves should be vanishingly rare, but the **Cumulative Short Straddle P&L** plot reveals a sudden $-21.63\%$ cliff in February–March $2020$. Real markets experience abrupt crashes and fat-tailed moves that Black-Scholes severely underprices.

---

## Extension (optional)

### Q7. What you tested
If you did an extension (a different strategy, a before-and-after-2021 split, or different strikes), describe what you tested and what you found. Include at least one number from your results.

**Your answer:**

*(Not attempted.)*

---

## Final write-up (about one page)

### Q8. Where did Black-Scholes work, and where didn't it?
Draw on your results from Parts 2 to 4. A strong answer uses numbers from your own results and names the specific assumptions that broke.

**Your answer:**

The Black-Scholes model is remarkably effective as a mathematical framework for understanding option mechanics, sensitivities, and relative pricing, even though several of its core assumptions break down in real markets. In Parts 1 and 2, the model worked cleanly for theoretical pricing and risk management. My pricer matched the benchmark call value ($4.5817$ for $S=100, K=105, T=0.5, r=5\%, \sigma=20\%$) and satisfied put-call parity to machine precision across all three test cases. It also captured the fundamental intuition behind option Greeks: the price-vs-spot curve stayed smoothly above the expiry payoff, the price-vs-volatility plot showed nearly linear sensitivity (vega) from $2.00$ to $12.65$, and the concave price-vs-time curve illustrated how time decay accelerates as $T \to 0$. Similarly, the analytical delta formula $N(d_1)$ matched the numerical finite-difference derivative to seven decimal places ($0.5841415$ vs. $0.5841415$ at $S=K=100$), giving traders a reliable local hedging ratio. Even in Part 3, Black-Scholes proved indispensable in reverse: using bisection, the model translated option prices into implied volatilities (recovering $0.250000$ on the synthetic checkpoint), giving market participants a universal language to compare options across strikes and maturities.

Where Black-Scholes broke down was when its simplifying assumptions met real market behavior in Parts 3 and 4. First, the model assumes **constant volatility across all strikes and over time**. In Part 3, implied volatility was not flat—it exhibited a pronounced skew from $21.0\%$ at strike $85$ down to $15.0\%$ at strike $115$, reflecting asymmetric demand for downside protection. In Part 4, the VIX-vs-realized-volatility plot showed that volatility is strongly time-varying and clusters during crises, jumping from calm levels around $12\%\text{--}18\%$ to extreme spikes in $2020$. Second, Black-Scholes assumes **continuous, lognormal price paths with no jumps or fat tails**. Across $128$ monthly short ATM straddles on Nifty from $2015$ to $2025$, selling options priced at India VIX was profitable on average: sellers collected an average premium of $3.89\%$ of $S_0$ against an average payoff of $3.44\%$, earning $+0.45\%$ per month with a $65.6\%$ win rate. That positive edge exists precisely because markets price in a volatility risk premium above realized volatility. Yet the trade entered on `2020-02-26` lost $-21.63\%$ in a single month—a massive fat-tail jump that a normal-return model treats as virtually impossible. Finally, the model assumes **frictionless, continuous delta-hedging**, whereas holding an unhedged straddle (or hedging discretely during a crash) exposes sellers to severe gap risk.

In short, Black-Scholes works well as a baseline pricing engine, a tool for computing local Greeks like delta, and a quoting convention for implied volatility. It fails whenever constant volatility and normal-return assumptions are taken literally, making it unreliable for pricing deep out-of-the-money tails or managing crash risk without adjustments like volatility surfaces and stress testing.
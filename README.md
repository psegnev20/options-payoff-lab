# options-payoff-lab

Profit and loss at expiry, net of option premiums, for a long call, a long put,
a bull call spread and a straddle, with a plot of each.

## Files

### `payoff_new.py` (current version)
Four functions; each takes a stock price or a NumPy array of stock prices `S`
at expiry and returns the P&L net of premiums:

- `payoff_longcall(S, K, c)`: long call with strike K and premium c,
  max(S − K, 0) − c.
- `payoff_longput(S, K, p)`: long put with strike K and premium p,
  max(K − S, 0) − p.
- `payoff_bull_call_spread(S, K1, K2, c, v)`: long call at K1 (premium c paid)
  and short call at K2 (premium v received),
  max(S − K1, 0) − max(S − K2, 0) − c + v.
- `payoff_straddle(S, K1, K2, c, p)`: long put at K1 (premium p) and long call
  at K2 (premium c). With K1 = K2 it is a straddle.

Running the file prints the four P&L arrays and opens a 2×2 matplotlib figure,
one panel per position, for stock prices from 0 to 200. Each panel marks the
breakeven of its example with a vertical line:

| Position         | Example                                    | Breakeven  |
|------------------|--------------------------------------------|------------|
| Long call        | K = 100, premium 5                         | 105        |
| Long put         | K = 100, premium 5                         | 95         |
| Bull call spread | K1 = 100 (premium 7), K2 = 110 (premium 5) | 102        |
| Straddle         | K = 100, premiums 5 + 5                    | 90 and 110 |

### `test_payoff.py`
One pytest test: the long call above (K = 100, premium 5) has zero P&L at its
breakeven, S = 105.

### `payoff.py`
An earlier version, kept for reference: scalar call and put payoffs and a
call-spread payoff, without premiums, checked with inline `assert` statements.
It is not used by `payoff_new.py` or by the test.

## How to run

From the repository root:

```
pip install -r requirements.txt
python payoff_new.py
python -m pytest
```

# WC2026 Predictor 🏆

Monte Carlo simulator for the 2026 FIFA World Cup built on top of an XGBoost 
match outcome classifier trained on 30+ years of international football results.

## How it works

1. **Elo ratings** - rolling Elo with confederation multipliers and K-factor 
   scaling, computed from ~49,000 historical matches (1990–2025)
2. **Style vectors** - per-team features: avg goals scored/conceded, defensive 
   consistency, big-game win rate
3. **XGBoost classifier** - predicts W/D/L probabilities for any matchup
4. **Monte Carlo simulation** - runs 5,000 full tournaments through the official 
   2026 bracket structure to produce win probabilities

## Results (5,000 simulations)

| Team   | Win Probability |

| Argentina |  18.90% |
| Spain     |  15.92% |
| France    |  7.66%  |
| Portugal  |  6.82%  |
| England   |  5.76%  |
| Brazil    |  4.72%  |
| Morocco   |  4.22%  |
| Germany   |  4.20%  |

[Full results in notebook]

## Limitations

- Model trained on historical data up to late 2025. 2026 squad fitness, 
  injuries, and current form are not factored in.
- Round of 16 bracket linkages are approximate — exact FIFA third-place 
  assignment table not implemented.
- Test accuracy: 59.4% on 64 World Cup 2022 matches.
- Draw recall remains weak (0.36).

## Stack

Python · XGBoost · scikit-learn · pandas · numpy · Google Colab

## Author
Brendon Zvenhamo  

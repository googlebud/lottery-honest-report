# Randomness Audit (is there anything to predict?)

Monte-Carlo p-values vs 3000 simulated fair-drum histories of identical shape. Holm-adjusted across all tests.

| Game | Draws | Test | p (raw) | p (Holm) |
| :-- | --: | :-- | --: | --: |
| max | 767 | freq | 0.9047 | 1.000 |
| max | 767 | weekday | 0.8907 | 1.000 |
| max | 767 | serial | 0.4259 | 1.000 |
| max | 767 | pairs | 0.0457 | 0.913 |
| max | 767 | sum | 0.5725 | 1.000 |
| max | 767 | hotcold | 0.1376 | 1.000 |
| 649 | 2907 | freq | 0.1709 | 1.000 |
| 649 | 2907 | weekday | 0.3269 | 1.000 |
| 649 | 2907 | serial | 0.5755 | 1.000 |
| 649 | 2907 | pairs | 0.4305 | 1.000 |
| 649 | 2907 | sum | 0.0180 | 0.396 |
| 649 | 2907 | hotcold | 0.2959 | 1.000 |
| ontario49 | 1736 | freq | 0.0080 | 0.184 |
| ontario49 | 1736 | weekday | 0.0043 | 0.104 |
| ontario49 | 1736 | serial | 0.3056 | 1.000 |
| ontario49 | 1736 | pairs | 0.0293 | 0.616 |
| ontario49 | 1736 | sum | 0.8394 | 1.000 |
| ontario49 | 1736 | hotcold | 0.1170 | 1.000 |
| grand | 1006 | freq | 0.6521 | 1.000 |
| grand | 1006 | weekday | 0.7221 | 1.000 |
| grand | 1006 | serial | 0.3702 | 1.000 |
| grand | 1006 | pairs | 0.9700 | 1.000 |
| grand | 1006 | sum | 0.6245 | 1.000 |
| grand | 1006 | hotcold | 0.1889 | 1.000 |

Tests run: 24. Significant after Holm (<0.05): **0** [].

Under a fair drum about 5% of raw p-values fall below 0.05 by chance (expected 1.2); observed raw<0.05: 5.

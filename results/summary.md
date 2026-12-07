# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 972 | 1992 | live |
| base-tool-few | tool | few | 1.00 | 1.00 | 1.00 | 1930 | 3906 | live |
| base-sql-few | sql | few | 0.00 | 0.00 | 1.00 | 477 | — | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 972 | 1992 | live |
| adapted-sql-few | sql | few | 0.00 | 0.00 | 1.00 | 477 | — | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "zero",
 "k": 1,
 "pass_k": {
  "base_best": 1.0,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 1992,
  "adapted": 1992
 },
 "regression": {
  "contract": "sql",
  "base": 0.0,
  "adapted": 0.0,
  "delta": 0.0
 }
}
```

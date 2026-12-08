# Weather Observation Station 18

| Field      | Value |
|------------|-------|
| Date       | 2026-12-08 |
| Difficulty | Medium |
| Link       | [HackerRank](https://www.hackerrank.com/challenges/weather-observation-station-18/problem) |
| Dialect    | MySQL |
| Status     | Passed |

> Repeat: first solved on [Day 5 (2026-10-19)](../2026-10-19/04-medium-weather-observation-station-18.md). Solved again today.

## Problem

Take two points: P1 = (min `LAT_N`, min `LONG_W`) and P2 = (max `LAT_N`, max `LONG_W`). Find the Manhattan distance between them, rounded to 4 decimal places.

## Intuition

The Manhattan distance between (a, b) and (c, d) is `|a - c| + |b - d|`. P2 uses the maxima and P1 uses the minima, so each difference is already zero or positive and no `ABS` is needed.

## Solution walkthrough

1. `MAX(LAT_N) - MIN(LAT_N)` is the north-south distance between the two points.
2. `MAX(LONG_W) - MIN(LONG_W)` is the east-west distance.
3. Adding them gives the Manhattan distance.
4. `ROUND(..., 4)` rounds the result to 4 decimal places.

## SQL

```sql
SELECT ROUND(MAX(LAT_N) - MIN(LAT_N) +
 MAX(LONG_W) - MIN(LONG_W), 4) FROM STATION
```

## Notes

- Same query as Day 5.
- Compare with Weather Observation Station 19 (01 today), which uses the same two points but the straight-line distance.

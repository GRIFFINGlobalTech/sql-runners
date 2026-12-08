# Weather Observation Station 19

| Field      | Value |
|------------|-------|
| Date       | 2026-12-08 |
| Difficulty | Medium |
| Link       | [HackerRank](https://www.hackerrank.com/challenges/weather-observation-station-19/problem) |
| Dialect    | MySQL |
| Status     | Passed |

## Problem

Take two points: P1 = (min `LAT_N`, min `LONG_W`) and P2 = (max `LAT_N`, max `LONG_W`). Find the Euclidean distance between them, rounded to 4 decimal places.

## Intuition

The Euclidean distance is the straight-line distance: `sqrt((x2 - x1)^2 + (y2 - y1)^2)`. Here x is latitude and y is longitude, so each difference is just `MAX - MIN` of that column. Square both, add them, then take the square root.

## Solution walkthrough

1. `MAX(LAT_N) - MIN(LAT_N)` is the latitude gap between the two points.
2. `MAX(LONG_W) - MIN(LONG_W)` is the longitude gap.
3. `POWER(..., 2)` squares each gap, and the two squares are added.
4. `SQRT(...)` gives the straight-line distance.
5. `ROUND(..., 4)` rounds it to 4 decimal places.

## SQL

```sql
SELECT ROUND(
    SQRT(
        POWER(MAX(LAT_N) - MIN(LAT_N), 2) + 
        POWER(MAX(LONG_W) - MIN(LONG_W), 2)
    ), 4
)
FROM STATION;
```

## Notes

- Same two points as Weather Observation Station 18 (02 today). WOS 18 adds the gaps (Manhattan distance), WOS 19 squares them, adds them and takes the root (Euclidean distance).

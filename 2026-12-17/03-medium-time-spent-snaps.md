# Time Spent Snaps

| Field      | Value |
|------------|-------|
| Date       | 2026-12-17 |
| Difficulty | Medium |
| Link       | [DataLemur](https://datalemur.com/questions/time-spent-snaps) |
| Dialect    | PostgreSQL |
| Status     | Passed |

## Problem

Tables: `activities(activity_id, user_id, activity_type, time_spent, activity_date)` and `age_breakdown(user_id, age_bucket)`. For each age bucket, find the percentage of time spent sending snaps and the percentage of time spent opening snaps. Chatting activity is ignored, so the two percentages are taken out of the send + open time only. Output `age_bucket`, `send_perc` and `open_perc`, rounded to 2 decimals.

## Intuition

Each age bucket needs two numbers that share one denominator: send time and open time, both divided by the total of send + open time. That is conditional aggregation: `SUM(CASE WHEN ...)` for the top of each fraction, and `SUM(time_spent)` for the bottom. Filtering to `send` and `open` in `WHERE` keeps `chat` out of the denominator.

## Solution walkthrough

1. Join `activities` to `age_breakdown` on `user_id` to attach an age bucket to every activity.
2. `WHERE activity_type IN ('send', 'open')` drops chat rows before anything is summed.
3. `GROUP BY age_bucket` gives one row per bucket.
4. `SUM(CASE WHEN activity_type = 'send' THEN time_spent ELSE 0 END)` is the send time; the same with `'open'` is the open time.
5. Divide each by `SUM(time_spent)` (send + open only, thanks to step 2) and multiply by `100.0` so the division is decimal, not integer.
6. `ROUND(..., 2)` for two decimals.

## SQL

```sql
SELECT 
  ab.age_bucket,
  ROUND(
    100.0 * SUM(CASE WHEN a.activity_type = 'send' THEN a.time_spent ELSE 0 END) 
    / SUM(a.time_spent), 
    2
  ) AS send_perc,
  ROUND(
    100.0 * SUM(CASE WHEN a.activity_type = 'open' THEN a.time_spent ELSE 0 END) 
    / SUM(a.time_spent), 
    2
  ) AS open_perc
FROM activities AS a
INNER JOIN age_breakdown AS ab 
  ON a.user_id = ab.user_id
WHERE a.activity_type IN ('send', 'open')
GROUP BY ab.age_bucket;
```

## Notes

- Starting the multiplication with `100.0` forces decimal division. `SUM(...) / SUM(...)` on two integers would round down to 0 first.
- Same SUM(CASE) idea as Laptop vs. Mobile Viewership (Day 19), now with a shared denominator.

# Individual Release Forecast

**Backlog scope:** 12 active stories  
**Total estimated effort:** 30 story points  
**Contributor:** one person — @Elgit4

## Forecast scenarios

| Scenario | Assumed individual velocity | Calculation | Forecast duration |
|---|---:|---:|---:|
| Best case | 12 points/week | 30 ÷ 12 = 2.5 weeks | **3 weeks** |
| Likely case | 8 points/week | 30 ÷ 8 = 3.75 weeks | **4 weeks** |
| Worst case | 5 points/week | 30 ÷ 5 = 6 weeks | **6 weeks** |

The duration is rounded up to a complete week. These are planning scenarios for one contributor, not measured velocity and not a delivery promise.

## Explicit assumptions

1. The scope is the 12 active GitHub issues (#2–#6 and #8–#14), currently estimated at 30 points.
2. One contributor is responsible for implementation, testing, documentation and board updates.
3. A week represents one normal working week. Study commitments, examinations, illness and other interruptions can reduce capacity.
4. Velocity counts only story points accepted as Done after every acceptance criterion and the Definition of Done have been checked.
5. Work in Backlog, Ready, In Progress or Review/Test does not count as completed velocity.
6. Best-case velocity assumes a stable week, few interruptions, clear source data and limited rework.
7. Likely velocity allows for implementation, debugging, testing, documentation and ordinary study-related interruptions.
8. Worst-case velocity allows for uncertainty in product assets, integration defects, accessibility fixes and reduced available study time.
9. No historical completed-point dataset was found in the repository; therefore the three velocity values are assumptions rather than statistical forecasts.
10. The backlog is assumed not to grow. Any new scope must be estimated and added to the remaining-work total before recalculating the forecast.

## Reforecast method

At the end of each complete week, record the points of stories that reached Done and passed acceptance. After three comparable weeks, calculate:

- **Average velocity:** total accepted points ÷ number of observed weeks.
- **Observed range:** lowest and highest weekly accepted points.
- **Remaining forecast:** remaining points ÷ average velocity, rounded up to a whole week.

Keep incomplete work out of the completed-point total. Record blockers and scope changes separately so they are not hidden in the velocity figure.

## Forecast interpretation

The likely scenario is the most useful planning baseline: **approximately four weeks** for the current 30-point scope at an assumed eight points per week. The best and worst cases express uncertainty around that assumption. Replace these scenarios with observed personal throughput when enough real completed work exists.
# Release Forecast

Backlog scope: 30 proposed story points across 12 active stories.

## Forecast scenarios

| Scenario | Assumed velocity | Calculation | Forecast duration |
|---|---:|---:|---:|
| Best case | 12 points/week | 30 ÷ 12 = 2.5 | 3 weeks (rounded up) |
| Likely case | 10 points/week | 30 ÷ 10 = 3.0 | 3 weeks |
| Worst case | 6 points/week | 30 ÷ 6 = 5.0 | 5 weeks |

These are scenario calculations, not a commitment or a claim about measured team velocity.

## Assumptions
1. The forecast includes exactly the 12 active issues (#2–#6 and #8–#14), totalling 30 proposed points.
2. Velocity means story points accepted as Done per complete week; started, blocked or in-review work does not count.
3. Best, likely and worst velocities are assumed as 12, 10 and 6 points/week respectively.
4. Scope, team size, availability, working agreements and story mix remain broadly stable.
5. There are no major external dependencies, unplanned absences or significant rework.
6. The best-case arithmetic produces 2.5 weeks; because delivery is not assumed to be fractional, the practical forecast is rounded up to 3 weeks.
7. No historical completed-point data was found in the repository at inspection. The scenarios must be recalibrated after the team has real completed work.

## Reforecast rule
After each completed week, calculate actual velocity as the sum of accepted Done points during that week. Once at least three comparable weekly observations exist, use the observed average and range to replace the provisional assumptions. Record scope changes separately; do not silently change the denominator.

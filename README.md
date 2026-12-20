# US Custody Holiday Dates & Overnight Counts (2026-2027)

Open dataset (CC-BY-4.0) of statutory US custody holiday dates, exchange times, and 2027 overnight counts computed from published state statutes and local court rules. Maintained by [Custody Year](https://custodyyear.com).

These tables are planning drafts derived from official state texts. Always check dates and pickup times against your own signed court order and your child's school district calendar.

## Files

- [`data/holidays-2026-2027.csv`](data/holidays-2026-2027.csv): 137 dated holiday rows across 6 US jurisdictions (2026 and 2027).
- [`data/holidays-2026-2027.json`](data/holidays-2026-2027.json): Same holiday dataset in structured JSON with statute citations and verification dates.
- [`data/overnight-splits-2027.csv`](data/overnight-splits-2027.csv): Exact 2027 overnight counts and annual exchanges for 7 common schedules.
- [`data/overnight-splits-2027.json`](data/overnight-splits-2027.json): Structured JSON version of the 2027 overnight splits.

## 2027 Overnight Counts & Annual Exchanges

Calculated for the 365 nights of 2027 (non-leap year, starting Friday, January 1, 2027) before holiday overrides. Compare custom start dates and holiday overrides in the [Custody Year Overnight Calculator](https://custodyyear.com/overnight-calculator).

| Schedule | Parent A Nights | Parent B Nights | Split (%) | Exchanges / Year | Max Stretch (A / B) | Interactive Tool |
| --- | ---: | ---: | --- | ---: | --- | --- |
| Alternating weeks | 183 | 182 | 50.1% / 49.9% | 52 | 7 / 7 nights | [Open](https://custodyyear.com/overnight-calculator?pattern=alt-weeks) |
| 2-2-3 | 183 | 182 | 50.1% / 49.9% | 156 | 3 / 3 nights | [Open](https://custodyyear.com/overnight-calculator?pattern=2-2-3) |
| 2-2-5-5 | 183 | 182 | 50.1% / 49.9% | 104 | 5 / 5 nights | [Open](https://custodyyear.com/overnight-calculator?pattern=2-2-5-5) |
| 3-4-4-3 | 182 | 183 | 49.9% / 50.1% | 104 | 4 / 4 nights | [Open](https://custodyyear.com/overnight-calculator?pattern=3-4-4-3) |
| 60/40 (4-3 every week) | 208 | 157 | 57% / 43% | 104 | 4 / 3 nights | [Open](https://custodyyear.com/overnight-calculator?pattern=4-3) |
| 70/30 (every weekend) | 260 | 105 | 71.2% / 28.8% | 104 | 5 / 2 nights | [Open](https://custodyyear.com/overnight-calculator?pattern=5-2) |
| Every other weekend | 53 | 312 | 14.5% / 85.5% | 52 | 2 / 12 nights | [Open](https://custodyyear.com/overnight-calculator?pattern=eow) |

## 2027 Statutory Holiday Dates by State

Full 2026 and 2027 rows (including even/odd year rotation) are in the CSV and JSON files. Rows marked **School Est. = Yes** depend on a local school district's dismissal or return date and use a standard Friday-before / Monday-after estimate.

### Texas (2027)
Statute: [Texas Family Code, Chapter 153, Subchapter F (Standard Possession Order)](https://statutes.capitol.texas.gov/Docs/FA/htm/FA.153.htm) · Checked: `2026-11-28` · Interactive calendar: [custodyyear.com/texas](https://custodyyear.com/texas)

| Holiday | 2027 Start | 2027 End | Default Parent (2027) | School Est. |
| --- | --- | --- | --- | --- |
| Thanksgiving | 2027-11-19 15:30 | 2027-11-28 18:00 | Possessory conservator (non-custodial) | Yes |
| Christmas break – first half | 2027-12-17 15:30 | 2027-12-28 12:00 | Managing conservator (custodial) | Yes |
| Christmas break – second half | 2027-12-28 12:00 | 2028-01-02 18:00 | Possessory conservator (non-custodial) | Yes |
| Mother's Day weekend | 2027-05-07 15:30 | 2027-05-10 08:00 | Mother | No |
| Father's Day weekend | 2027-06-18 18:00 | 2027-06-21 08:00 | Father | No |
| Summer possession (default) | 2027-07-01 18:00 | 2027-07-31 18:00 | Possessory conservator (non-custodial) | No |

### Utah (2027)
Statute: [Utah Code 81-9-302 (effective January 1, 2027)](https://le.utah.gov/xcode/Title81/Chapter9/C81-9-S302_2026050620270101.pdf) · Checked: `2026-11-28` · Interactive calendar: [custodyyear.com/utah](https://custodyyear.com/utah)

| Holiday | 2027 Start | 2027 End | Default Parent (2027) | School Est. |
| --- | --- | --- | --- | --- |
| Dr. Martin Luther King Jr. Day | 2027-01-15 17:30 | 2027-01-18 20:30 | Noncustodial parent | No |
| Presidents' Day | 2027-02-12 17:30 | 2027-02-15 20:30 | Custodial parent | Yes |
| Memorial Day | 2027-05-28 17:30 | 2027-05-31 20:30 | Custodial parent | No |
| Mother's Day | 2027-05-08 17:30 | 2027-05-09 20:30 | Mother | No |
| Father's Day | 2027-06-19 17:30 | 2027-06-20 20:30 | Father | No |
| Juneteenth | 2027-06-18 17:30 | 2027-06-19 17:30 | Custodial parent | No |
| Independence Day | 2027-07-03 17:30 | 2027-07-05 20:30 | Noncustodial parent | No |
| Pioneer Day | 2027-07-23 17:30 | 2027-07-25 20:30 | Custodial parent | No |
| Labor Day | 2027-09-03 17:30 | 2027-09-06 20:30 | Noncustodial parent | No |
| Halloween | 2027-10-31 15:00 | 2027-10-31 20:30 | Custodial parent | No |
| Thanksgiving | 2027-11-24 17:30 | 2027-11-28 20:30 | Custodial parent | Yes |
| Winter break – first half | 2027-12-17 17:30 | 2027-12-27 20:30 | Noncustodial parent | Yes |
| Winter break – second half | 2027-12-27 20:30 | 2028-01-02 20:30 | Custodial parent | Yes |

### Indiana (2027)
Statute: [Indiana Parenting Time Guidelines, Section II (effective January 1, 2022)](https://rules.incourts.gov/Content/parenting/section2/current.htm) · Checked: `2026-11-28` · Interactive calendar: [custodyyear.com/indiana](https://custodyyear.com/indiana)

| Holiday | 2027 Start | 2027 End | Default Parent (2027) | School Est. |
| --- | --- | --- | --- | --- |
| Martin Luther King Jr. Day weekend | 2027-01-15 18:00 | 2027-01-18 18:00 | Custodial parent | Yes |
| Presidents' Day weekend | 2027-02-12 18:00 | 2027-02-15 18:00 | Custodial parent | Yes |
| Memorial Day weekend | 2027-05-28 18:00 | 2027-05-31 18:00 | Custodial parent | No |
| Labor Day weekend | 2027-09-03 18:00 | 2027-09-06 18:00 | Custodial parent | No |
| Thanksgiving | 2027-11-24 18:00 | 2027-11-28 18:00 | Custodial parent | No |
| Easter weekend | 2027-03-26 18:00 | 2027-03-28 18:00 | Noncustodial parent | No |
| 4th of July | 2027-07-03 18:00 | 2027-07-05 18:00 | Noncustodial parent | No |
| Halloween evening | 2027-10-31 18:00 | 2027-10-31 21:00 | Noncustodial parent | No |
| Christmas vacation – first half | 2027-12-17 18:00 | 2027-12-25 18:00 | Noncustodial parent | Yes |
| Christmas vacation – second half | 2027-12-25 18:00 | 2028-01-02 18:00 | Custodial parent | Yes |
| Mother's Day weekend | 2027-05-07 18:00 | 2027-05-09 18:00 | Mother | No |
| Father's Day weekend | 2027-06-18 18:00 | 2027-06-20 18:00 | Father | No |

### Oklahoma (2027)
Statute: [Oklahoma AOC Advisory Guidelines – Standard Visitation Schedule with Forms (AOC Form 76, rev. 9/05)](https://www.oscn.net/datafiles/forms/aoc/domestic/standard-visitation-schedule.pdf) · Checked: `2026-11-28` · Interactive calendar: [custodyyear.com/oklahoma](https://custodyyear.com/oklahoma)

| Holiday | 2027 Start | 2027 End | Default Parent (2027) | School Est. |
| --- | --- | --- | --- | --- |
| Thanksgiving break | 2027-11-24 15:00 | 2027-11-29 08:00 | Noncustodial parent | Yes |
| Christmas break – first part | 2027-12-17 15:00 | 2027-12-27 18:00 | Custodial parent | Yes |
| Christmas break – balance | 2027-12-27 18:00 | 2028-01-03 08:00 | Noncustodial parent | Yes |
| Mother's Day weekend | 2027-05-07 18:00 | 2027-05-10 08:00 | Mother | No |
| Father's Day weekend | 2027-06-18 18:00 | 2027-06-21 08:00 | Father | No |
| July 4th | 2027-07-03 18:00 | 2027-07-05 18:00 | Custodial parent | No |
| Summer (regular weekends pause) | 2027-06-01 18:00 | 2027-08-16 08:00 | Custodial parent | Yes |
| Summer – June weeks | 2027-06-01 18:00 | 2027-06-15 18:00 | Noncustodial parent | No |
| Summer – July weeks | 2027-07-06 18:00 | 2027-07-20 18:00 | Noncustodial parent | No |
| Summer – August 1–8 | 2027-08-01 18:00 | 2027-08-08 18:00 | Noncustodial parent | No |

### South Dakota (July 2026 Guidelines) (2027)
Statute: [South Dakota Parenting Guidelines, Appendix A to SDCL ch. 25-4A (effective July 1, 2026)](https://sdlegislature.gov/Statutes/25-4A-A) · Checked: `2026-11-28` · Interactive calendar: [custodyyear.com/south-dakota](https://custodyyear.com/south-dakota)

| Holiday | 2027 Start | 2027 End | Default Parent (2027) | School Est. |
| --- | --- | --- | --- | --- |
| Martin Luther King Jr. Day weekend | 2027-01-15 15:15 | 2027-01-19 08:00 | Parent 1 (primary) | Yes |
| Presidents' Day weekend | 2027-02-12 15:15 | 2027-02-16 08:00 | Parent 2 (non-primary) | Yes |
| Easter weekend | 2027-03-25 15:15 | 2027-03-29 08:00 | Parent 1 (primary) | Yes |
| Mother's Day | 2027-05-09 08:00 | 2027-05-10 08:00 | Mother | No |
| Memorial Day weekend | 2027-05-28 15:15 | 2027-06-01 08:00 | Parent 1 (primary) | Yes |
| Juneteenth | 2027-06-19 08:00 | 2027-06-20 08:00 | Parent 2 (non-primary) | No |
| Father's Day | 2027-06-20 08:00 | 2027-06-21 08:00 | Father | No |
| 4th of July | 2027-07-03 17:00 | 2027-07-05 17:00 | Parent 2 (non-primary) | No |
| Labor Day weekend | 2027-09-03 15:15 | 2027-09-07 08:00 | Parent 2 (non-primary) | Yes |
| Native American Day weekend | 2027-10-08 15:15 | 2027-10-12 08:00 | Parent 1 (primary) | Yes |
| Halloween | 2027-10-31 15:15 | 2027-11-01 08:00 | Parent 2 (non-primary) | Yes |
| Thanksgiving weekend | 2027-11-24 15:15 | 2027-11-29 08:00 | Parent 1 (primary) | Yes |
| Winter break – first half | 2027-12-17 15:15 | 2027-12-28 08:00 | Parent 2 (non-primary) | Yes |
| Winter break – second half, with New Year's | 2027-12-28 08:00 | 2028-01-03 08:00 | Parent 1 (primary) | Yes |
| Christmas Eve | 2027-12-23 08:00 | 2027-12-25 08:00 | Parent 1 (primary) | No |
| Christmas Day | 2027-12-25 08:00 | 2027-12-27 08:00 | Parent 2 (non-primary) | No |

### Ohio (Franklin County) (2027)
Statute: [Franklin County Court of Common Pleas, Domestic and Juvenile Divisions – Local Rule 27.1 / Juv. R. 22.1, Model Parenting Time Schedule (orders from Jan 1, 2015)](https://drj.fccourts.org/Administration/Local-Rules/Domestic-Court-Rules/27-Model-visitation-schedule) · Checked: `2026-11-29` · Interactive calendar: [custodyyear.com/ohio](https://custodyyear.com/ohio)

| Holiday | 2027 Start | 2027 End | Default Parent (2027) | School Est. |
| --- | --- | --- | --- | --- |
| Martin Luther King Day weekend | 2027-01-15 18:00 | 2027-01-18 18:00 | Parent 1 (Mother / odd-year Group 1) | No |
| Presidents' Day weekend | 2027-02-12 18:00 | 2027-02-15 18:00 | Parent 2 (Father / even-year Group 1) | No |
| Mother's Day | 2027-05-09 10:00 | 2027-05-09 18:00 | Mother | No |
| Memorial Day weekend | 2027-05-28 18:00 | 2027-05-31 18:00 | Parent 2 (Father / even-year Group 1) | No |
| Father's Day | 2027-06-20 10:00 | 2027-06-20 18:00 | Father | No |
| Fourth of July | 2027-07-03 18:00 | 2027-07-04 18:00 | Parent 1 (Mother / odd-year Group 1) | No |
| Labor Day weekend | 2027-09-03 18:00 | 2027-09-06 18:00 | Parent 2 (Father / even-year Group 1) | No |
| Beggar's Night | 2027-10-31 16:30 | 2027-10-31 20:30 | Parent 1 (Mother / odd-year Group 1) | No |
| Thanksgiving | 2027-11-24 18:00 | 2027-11-28 18:00 | Parent 2 (Father / even-year Group 1) | Yes |
| Winter break – first half | 2027-12-17 18:00 | 2027-12-25 18:00 | Parent 1 (Mother / odd-year Group 1) | Yes |
| Winter break – second half | 2027-12-25 18:00 | 2028-01-02 18:00 | Parent 2 (Father / even-year Group 1) | Yes |

## Related Resources

- [Custody Year Interactive Calendar & .ics Export](https://custodyyear.com/build): Build a 2027 parenting plan calendar and subscribe in Google Calendar or Apple Calendar.
- [2027 State Schedule Guides](https://custodyyear.com/schedules): Overview of standard state schedules and common parenting-time splits.
- [2027 Co-Parenting App Cost Comparison](https://custodyyear.com/co-parenting-app-cost): Annual two-parent pricing comparison across major co-parenting apps.

## License & Citation

Published under **CC-BY-4.0**. You may use, copy, or redistribute these tables and CSV/JSON files with attribution to [Custody Year](https://custodyyear.com).

# Dublin Bikes: when do the stations empty out?

Dublin Bikes has a public feed that shows how many bikes are at each station right now, but it keeps no history. I built a small pipeline that saves the feed over time, cleans it, and shows it on a live dashboard.

**[Open the live dashboard](https://dublin-bikes-analysis-2afr8kyrdmu5wmmxbyawg6.streamlit.app/)**

![Average station occupancy by hour of day, weekday and weekend](images/weekday-vs-weekend.png)
*How full the stations were by hour, 4 to 13 August 2026. "Occupancy" is bikes at the station divided by its docks. The axis starts at 33%, so the dips look bigger than they are.*

## What I found

- **Weekdays have two dips.** Stations were about 39% full at 4am, 33% at 8am and 34.5% at 5pm.
- **Weekends are flatter.** They stayed between about 38% and 41% all day.
- **Some stations are nearly always empty, others nearly always full.** Grangegorman Lower (Central) averaged 2.5% full. Smithfield North averaged 84%.

This comes from a short window. Most of the weekday line is one full day (Tuesday 11 August) and part of a second (Wednesday 12 August, up to about 2pm). The morning dip shows on both days. The 5pm dip rests mostly on one.

## The data

| | First dataset | Since October |
|---|---|---|
| Dates | 4 to 13 Aug 2026 | 23 Oct 2026, still running |
| Collected by | my laptop | GitHub Actions |
| How often | every 5 minutes, with gaps | about 3 times a day |
| Snapshots | 1,220 | 213 |
| Stations | 114 | 113 |
| Rows | 139,080 | 24,069 |

One row is one station at one moment. That is **163,149 rows in total** on 25 December 2026.

## How it works

```
scripts/collect_data.py   saves one snapshot of the feed
scripts/clean_data.py     adds station details, drops repeats, converts UTC to Dublin time
scripts/ci_append.py      does both for one snapshot, for GitHub Actions
analysis/                 notebook with the charts
dashboard/app.py          Streamlit dashboard
data/published/           the cleaned data
```

The source is the [public GBFS feed](https://api.cyclocity.fr/contracts/dublin/gbfs/gbfs.json). It needs no API key.

## Run it

```bash
pip install -r requirements.txt
streamlit run dashboard/app.py
```

The data is in the repo, so this works straight away. For the charts, open `analysis/exploratory_analysis.ipynb`.

To collect your own data:

```bash
python scripts/collect_data.py --loop --interval 300   # every 5 minutes, Ctrl+C to stop
python scripts/clean_data.py
```

After that, the dashboard and notebook use your data and not mine. On Windows, Task Scheduler can run `scripts/run_collector_task.vbs` instead (change the Python path in `run_collector_task.ps1` first).

## Two things that went wrong

- **Missing mornings.** The first dataset has big gaps and there was never an error. The log showed runs stopping cleanly and starting again hours later. My laptop was going to sleep. I moved the collector to GitHub Actions so it does not need my laptop.
- **Every hour was off by one.** The feed is in UTC and Dublin was on summer time, so 8am was labelled 7am. `clean_data.py` now converts to Dublin time first.

## Limits

- **GitHub does not run on time.** I ask for a run every 30 minutes. In the first 63 days I got 213 snapshots, with about 6.6 hours between them typically and 25 hours at worst. Each run now takes 4 snapshots, 30 minutes apart, to get more out of the runs that do start. There will still be gaps. Steady 30-minute data would need a small server.
- **The two datasets are uneven.** August has almost six times more rows, so it dominates the dashboard averages.
- **Empty does not always mean popular.** The feed shows bikes at stations, not trips, and vans move bikes around too.
- **Small gaps in the feed.** 188 rows have no station name. Heuston Bridge (North) is not in the data since October.
- **No automated tests yet.**

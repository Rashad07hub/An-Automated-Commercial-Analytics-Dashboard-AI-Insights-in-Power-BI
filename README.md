# An Automated Commercial Analytics Dashboard & AI Insights in Power BI

A 5-page Power BI command centre for a long-distance mobility operator running
routes between Amsterdam, Zurich and Barcelona. It tracks seats sold, revenue,
load factor and break-even for every departure, flags departures at risk with
rule-based alerts, and writes a plain-English daily commercial brief.

![Commercial Analytics Dashboard overview](images/01-overview.png)

## The problem

A commercial team has to decide every morning which departures need action:
a price change, a CRM push, a partnership deal or nothing at all. Checking
hundreds of upcoming departures by hand is slow, so the dashboard ranks them,
explains why, and recommends the next step.

## Report pages

| Page | What it answers |
| --- | --- |
| **Overview** | How are we doing today? Seats sold, revenue booked, average ticket price, load factor, departures at risk, cancellation rate and a smart daily brief |
| **Departure Control Center** | Which departures need attention? Every departure with seats sold, gap to break-even, pace label, status, recommended action and a priority key |
| **Route Performance** | Which routes earn the most? Load factor, % of departures above break-even, average fare, revenue per departure and sell-out frequency by route, weekday and month |
| **Booking Curves** | Is a departure selling faster or slower than normal? Booking pace against benchmark, P25 and P75 curves by days to departure |
| **Alerts & Daily Brief** | What changed today? Alerts by severity, the full daily brief, the alert rules and an alerts log |

| Departure Control Center | Route Performance |
| --- | --- |
| ![Departure Control Center](images/02-departure-control-center.png) | ![Route Performance](images/03-route-performance.png) |
| **Booking Curves** | **Alerts & Daily Brief** |
| ![Booking Curves](images/04-booking-curves.png) | ![Alerts and Daily Brief](images/05-alerts-and-daily-brief.png) |

## Automation and insights

- **Rule-based alerts:** five rules flag departures that are below target
  inside the late window, filling fast (7-day gain), in high demand or sold
  out, needing attention, or whose booking pace collapses within 14 days.
  Thresholds such as `pace_index = 0.6` and `seats_7d = 5` live in a rules
  table, so they can be changed without editing the report.
- **Recommended actions:** each departure gets a status (approaching
  break-even, needs attention, high demand) and a next step such as
  *Monitor*, *Push CRM / retargeting / partnerships* or *Commercial
  intervention required*.
- **Forecasts:** a low, high and final seat forecast per departure, with a
  pace label (behind pace, on track, above average).
- **Smart daily brief:** a generated text summary of today's bookings,
  upcoming departures, departures that need attention and opportunities.

## Key insights (snapshot as of 27 Oct 2026)

- **216 upcoming departures**, 6 already above break-even and 135 at risk;
  11 are likely to sell out.
- **Barcelona ⇄ Zurich is the strongest route pair:** 80% average load factor
  and 77–79% of departures above break-even, against 50–53% load factor on
  Amsterdam ⇄ Zurich.
- **Zurich → Barcelona earns €1,603.8 per departure**, about twice the
  Amsterdam → Zurich route (€727.5).
- **Fridays and Saturdays sell the most seats** on every route.

## Tools and skills

Power BI Desktop · Power Query · DAX · data modelling · forecasting ·
alert rules · automated narrative

## Repository structure

```text
├── dashboard/commercial-analytics-dashboard.pbix   ← open in Power BI Desktop
├── docs/commercial-analytics-dashboard.pdf         ← PDF export of all pages
├── images/                                         ← page screenshots
└── README.md
```

## How to use

1. Download or clone this repository.
2. Open `dashboard/commercial-analytics-dashboard.pbix` in
   [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the page buttons at the top right to move between pages.

No Power BI? Open the
[PDF export](docs/commercial-analytics-dashboard.pdf).

## About me

I'm Md Rashadul Islam, a data analyst who builds Power BI and Looker Studio
dashboards with SQL and Python. Open to freelance dashboard and data analysis
projects on Upwork.

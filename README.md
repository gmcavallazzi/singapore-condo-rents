# 🇸🇬 Singapore Rent & MRT Map

An interactive map of Singapore's MRT and LRT network that shows:

- **Journey time** from every station to a destination you choose (one-north by default), with the route, changes and nearby stations worth walking to.
- **Condo rents near each station** for studios, 1-bed, 2-bed and 3+ bed flats: the median and the middle half (25th–75th percentile) of signed leases within 800 m, plus rent per sq ft.
- **Commute vs rent chart** with a budget line, a max-commute slider and a list of stations where at least a quarter of leases fit the budget.

Live site: https://gmcavallazzi.github.io/singapore-condo-rents/

It is a single static `index.html` with no build step and no tracking. Shortlists and notes are saved only in your own browser.

## How the numbers are made

- **Journey times** are estimates, platform to platform on a typical weekday: about 2¼ min between MRT stations (1½ on LRT), plus average waits and walks at each change.
- **Rents** come from URA's private residential rental contracts for July 2025 to June 2026 (condos and executive condos only; HDB flats and landed houses are not included). A lease counts for every station within 800 m (straight line) of its condo, so neighbouring stations can share leases. A station needs at least 5 leases for a figure. URA does not record studios separately, so "Studio" means 1-bed leases under 40 m². Rent per sq ft uses the middle of URA's 10 m² size bands, so it is approximate.

## Data and attribution

Contains information from URA private residential rental contracts accessed on 3 December 2026 from URA, made available under the terms of the [Singapore Open Data Licence v1.0](https://data.gov.sg/open-data-licence). This project is not affiliated with or endorsed by URA.

Rail line shapes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database Licence (ODbL).

Station locations from [sgraildata](https://github.com/cheeaun/sgraildata).

All figures are estimates provided as is, without warranty. Check before you rely on them.

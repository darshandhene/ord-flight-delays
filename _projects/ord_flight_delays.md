---
name: "Why Are Flights into O'Hare Late?"
tools: [Python, Altair, vega-lite]
image: assets/pngs/ord_heatmap.png
description: "Bad weather gets the blame, but it causes only about 4 of every 100 late flights. By Trupti Reddy, Omkar Chougule and Darshan Dhene."
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Why Are Flights into O'Hare Late?

**By Trupti Reddy, Omkar Chougule and Darshan Dhene** · IS 445 Data Visualization, Final Project

*Bad weather gets the blame, but it is behind only about 4 of every 100 late flights. Most delays come from the air traffic system, from planes still late from their last trip, and from the airlines themselves.*

<div style="border: 2px dashed #f2a600; background: #fff8e6; color: #222; padding: 12px 16px;"><strong>Darshan:</strong> intro paragraph goes here (who flies through O'Hare, why delays matter, what the reader will find out).</div>

## When are O'Hare arrivals late, and whose flights?

Since 2018, about one in five flights landing at Chicago O'Hare has arrived at least 15 minutes behind schedule. That share rises and falls with the seasons, and it fell sharply during the 2020 pandemic, when there were far fewer flights. The chart below lets you look at any month or group of months.

**How to read it.** In the grid on the left, each square is one month. Rows are years and columns are months, and a darker blue means more flights arrived late. Click a square and the bars on the right change to show only that month. Hold Shift and click to add more squares, for example every December, or a whole summer. Double-click to go back to all months. Each bar on the right is one airline. Its length is the share of that airline's O'Hare arrivals that were late, and the colors show why: the airline itself (crew, maintenance, baggage), a plane that arrived late from its previous flight, the air traffic system (congestion and air traffic control), extreme weather, or security. Hover over any square or bar for the exact numbers.

<vegachart schema-url="{{ site.baseurl }}/assets/json/dashboard.json" style="width: 100%"></vegachart>

*Arriving flights at Chicago O'Hare (ORD), January 2018 to the latest month available, by month and by the 8 airlines with the most O'Hare arrivals. Other carriers are grouped as "Other airlines". A flight counts as late when it arrives 15 or more minutes behind schedule. The grid uses a single blue scale because it shows one amount (how many flights were late), from less to more. The five causes have no natural order, so each gets its own distinct color. We use the same five colors in every chart on this page. Source: Bureau of Transportation Statistics, Airline On-Time Statistics and Delay Causes.*

<div style="border: 2px dashed #f2a600; background: #fff8e6; color: #222; padding: 12px 16px;"><strong>Darshan:</strong> story paragraph on the main chart: weather causes only ~4% of delays, and the airline comparison.</div>

## Has each airline's story changed over time?

Pick an airline from the menu under the chart to see its late flights month by month since 2018, split by cause. "All airlines" shows O'Hare as a whole. Watch for the dip in 2020 and for the summer and December peaks. Compare how much of each bar is the airline's own fault (blue) and how much comes from the air traffic system (green).

<vegachart schema-url="{{ site.baseurl }}/assets/json/airline_causes.json" style="width: 100%"></vegachart>

*Share of each month's O'Hare arrivals that were 15+ minutes late, split by delay cause, for the airline chosen in the menu. We use stacked bars, one per month, so you can read both the total and each cause's part of it. Source: Bureau of Transportation Statistics.*

<div style="border: 2px dashed #f2a600; background: #fff8e6; color: #222; padding: 12px 16px;"><strong>Darshan:</strong> contextual chart 1 (NOAA Chicago weather vs. % of flights delayed) and the December 2022 winter storm paragraph.</div>

<div style="border: 2px dashed #f2a600; background: #fff8e6; color: #222; padding: 12px 16px; margin-top: 12px;"><strong>Darshan:</strong> contextual chart 2 (O'Hare vs. Atlanta, Dallas and Denver).</div>

## Sources

- **Main data:** Bureau of Transportation Statistics, U.S. Department of Transportation. [Airline On-Time Statistics and Delay Causes](https://www.transtats.bts.gov/OT_Delay/OT_DelayCause1.asp). Our cleaned O'Hare file is [ord_delays.csv](https://github.com/truptireddy23/ord-flight-delays/blob/main/data/ord_delays.csv).
- **Charts:** the two charts above are our own, made with Python and Altair. Code: [part2_ord_flight_delays.ipynb](https://github.com/truptireddy23/ord-flight-delays/blob/main/python_notebooks/part2_ord_flight_delays.ipynb) (data cleaning) and [make_charts.py](https://github.com/truptireddy23/ord-flight-delays/blob/main/make_charts.py) (article charts).

<div style="border: 2px dashed #f2a600; background: #fff8e6; color: #222; padding: 12px 16px;"><strong>Darshan:</strong> citations for the contextual charts (NOAA, other hub airports).</div>

<div class="left">
{% include elements/button.html link="https://github.com/truptireddy23/ord-flight-delays/blob/main/data/ord_delays.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/truptireddy23/ord-flight-delays/blob/main/python_notebooks/part2_ord_flight_delays.ipynb" text="The Analysis" %}
</div>

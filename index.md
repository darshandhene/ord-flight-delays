---
layout: default
title: "Flight Delays at O'Hare: Causes, Airlines and Weather"
---

<header class="article-head">
  <h1>Why are flights into O'Hare late?</h1>
  <p class="dek">Bad weather gets the blame, but it is behind only about 4 of every 100 late flights. Most delays come from the air traffic system, from planes still late from their last trip, and from the airlines themselves.</p>
  <p class="byline">By Trupti Reddy, Omkar Chougule and Darshan Dhene · IS 445 Data Visualization, Final Project</p>
</header>

<div class="todo"><strong>Darshan:</strong> intro paragraph goes here (who flies through O'Hare, why delays matter, what the reader will find out).</div>

## When are O'Hare arrivals late, and whose flights?

Since 2018, about one in five flights landing at Chicago O'Hare has arrived at least 15 minutes behind schedule. That share rises and falls with the seasons, and it fell sharply during the 2020 pandemic, when there were far fewer flights. The chart below lets you look at any month or group of months.

**How to read it.** In the grid on the left, each square is one month. Rows are years and columns are months, and a darker blue means more flights arrived late. Click a square and the bars on the right change to show only that month. Hold Shift and click to add more squares, for example every December, or a whole summer. Double-click to go back to all months. Each bar on the right is one airline. Its length is the share of that airline's O'Hare arrivals that were late, and the colors show why: the airline itself (crew, maintenance, baggage), a plane that arrived late from its previous flight, the air traffic system (congestion and air traffic control), extreme weather, or security. Hover over any square or bar for the exact numbers.

<figure class="chart">
  <div id="dashboard" class="vis"></div>
  <figcaption>Arriving flights at Chicago O'Hare (ORD), January 2018 to the latest month available, by month and by the 8 airlines with the most O'Hare arrivals. Other carriers are grouped as "Other airlines". A flight counts as late when it arrives 15 or more minutes behind schedule. Source: Bureau of Transportation Statistics, Airline On-Time Statistics and Delay Causes.</figcaption>
</figure>

<div class="todo"><strong>Darshan:</strong> story paragraph on the main chart: weather causes only ~4% of delays, and the airline comparison.</div>

## Has each airline's story changed over time?

Pick an airline from the menu under the chart to see its late flights month by month since 2018, split by cause. "All airlines" shows O'Hare as a whole. Watch for the dip in 2020 and for the summer and December peaks. Compare how much of each bar is the airline's own fault (blue) and how much comes from the air traffic system (green).

<figure class="chart">
  <div id="airline-causes" class="vis"></div>
  <figcaption>Share of each month's O'Hare arrivals that were 15+ minutes late, split by delay cause, for the airline chosen in the menu. Source: Bureau of Transportation Statistics.</figcaption>
</figure>

<div class="todo"><strong>Darshan:</strong> contextual chart 1 (NOAA Chicago weather vs. % of flights delayed) and the December 2022 winter storm paragraph.</div>

<div class="todo"><strong>Darshan:</strong> contextual chart 2 (O'Hare vs. Atlanta, Dallas and Denver).</div>

<footer>
  <p><strong>Data.</strong> <a href="https://www.transtats.bts.gov/OT_Delay/OT_DelayCause1.asp">Airline On-Time Statistics and Delay Causes</a>, Bureau of Transportation Statistics, U.S. Department of Transportation. Our cleaned O'Hare file: <a href="https://raw.githubusercontent.com/truptireddy23/ord-flight-delays/main/data/ord_delays.csv">ord_delays.csv</a>.</p>
  <p><strong>Code.</strong> <a href="https://github.com/truptireddy23/ord-flight-delays/blob/main/python_notebooks/part2_ord_flight_delays.ipynb">Data cleaning and analysis notebook</a> · <a href="https://github.com/truptireddy23/ord-flight-delays">GitHub repository</a></p>
  <div class="todo"><strong>Darshan:</strong> remaining citations (NOAA, other hub airports).</div>
</footer>

<script>
  const opts = { actions: false, renderer: "svg" };
  vegaEmbed("#dashboard", "{{ '/assets/json/dashboard.json' | relative_url }}", opts);
  vegaEmbed("#airline-causes", "{{ '/assets/json/airline_causes.json' | relative_url }}", opts);
</script>

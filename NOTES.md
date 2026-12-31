# NOTES
## Project details:
New project: Unusual Activity Detector

The tool looks at daily numbers, like a store's payment volume or a stock's price changes, and flags days that are unusually high or low compared with what's normal. That's anomaly detection, which is the kind of work Stripe describes in its fraud and payments projects.

What it does

Defines "normal." A shop's sales are higher on weekends, so a Saturday should be compared with other Saturdays, not with a Tuesday. For stock data, "normal" is the last year of price changes.
Sets a threshold. A day beyond the 95th percentile (or below the 5th) counts as unusual.
Flags and measures. It marks the unusual days and shows how far off each one was.
Plots. It graphs the data with the flagged days highlighted.

The two datasets

Simulated payment volume (the main test): You create a year of fake daily sales for an online shop, with a weekend pattern and random noise. Then you plant a few spikes and drops on purpose, like a sudden burst of orders or a payment outage. Because you know where they are, you can check how many your tool caught and how many false alarms it raised.
Real stock data: Download daily prices for one stock (from Yahoo Finance or FRED, both free), turn them into daily percent changes, and flag unusually bad days. This is also how banks think about risk (a measure called value at risk), so you can mention it as something you're curious about.

Plan

Simulate the fake shop data (we'll replace what's in detector.py).
Work out the normal level for each weekday and set the threshold.
Flag the unusual days and measure them.
Plot the results.
Write tests: no planted anomalies should give few flags, planted ones should get caught, and missing values shouldn't crash it.
Run it on real stock data with a one-year rolling baseline.
Write the README.

The hardest decision (for your README): Where do you set the threshold? Set it too low and you get constant false alarms. Set it too high and you miss real problems. Payments companies deal with exactly this tradeoff, so you can talk about it honestly.

How it connects to your research: The percentile threshold idea is the same one in your paper's marine heatwave definition. In your README, say only what you actually understand about that connection.


## [Date, what i did that time]

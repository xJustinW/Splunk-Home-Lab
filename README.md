# Splunk Enterprise Home Lab

In this lab, I practice using Splunk to search logs, chart the results, and build a dashboard. My main goal is to achieve basic literacy in SPL (Search Processing Language) so I can create meaningful searches and functional dashboards. The same skills apply in a network operations center (NOC) or a security operations center (SOC), and this project gives me a foundation for understanding SIEM (security information and event management) tools in general.

I am using mock data for this lab, so the results may not fully reflect a real environment. However, the dataset is sufficient for practicing and learning the core functionality of Splunk.

## Summary

- **Goal:** Learn enough SPL to turn raw logs into charts and a dashboard.
- **Tools:** Splunk Enterprise, SPL, and mock log data.
- **What I did:** Used Splunk's quick reports, wrote my own search for failed logins, and explored the chart type, format, and Trellis options for my visuals.
- **Result:** A search that charts failed logins by user over time, and a dashboard that brings my visuals together.

## Making Efficient Searches with Visualizations

SPL commands prepare search results so I can show them as tables, charts, and maps. These are some of the key commands:

- `timechart`: charts results over time.
- `chart`: groups results into a table that is ready to chart.
- `stats`: calculates statistics such as counts and averages.
- `iplocation`: looks up location details, such as city and country, for IP addresses.
- `geostats`: groups statistics by location so they can be shown on a map.
- `addtotals`: adds up the numeric fields in each result.
- `trendline`: calculates moving averages, which help show a trend.

### Quick reports

An easy way to visualize data is by using the **Reports** options for a field. Clicking on a report automatically adds the appropriate SPL command and field to the search.

<img src="https://i.imgur.com/dQm0hyj.png" height="80%" width="80%" alt="Quick Reporting"/>

For example, notice how `timechart avg(bytes)` is appended to the end of a search automatically.

<img src="https://i.imgur.com/jaaG07Q.png" height="80%" width="80%" alt="Appended Search"/>

### My own search: failed logins over time

Next, I created my own search, which charts failed logins for each user. Here is how I break it down:

```
index=security signature="Failed password"
| timechart count by user useother=f usenull=f limit=5
```

- `index=security`: searches the security index.
- `signature="Failed password"`: keeps only the events with the signature for failed login attempts.
- `timechart count by user`: counts the events over time, with a separate series for each user.
- `limit=5`: shows only the five users with the most failed logins.
- `useother=f`: hides the "OTHER" series, which would combine all the remaining users.
- `usenull=f`: hides the "NULL" series, which would hold events with no user.

Here is the search visualized.

<img src="https://i.imgur.com/TkPTlCu.png" height="80%" width="80%" alt="Security Search"/>

## Building a Dashboard

With the visualization knowledge gained, I can now create a dashboard. These are some of the options for adjusting each visual.

### Chart type

I can adjust the type of chart, table, or map I use by selecting this Chart dropdown.

<img src="https://i.imgur.com/bpgRudO.png" height="80%" width="80%" alt="Chart Options"/>

### Format options

I can adjust the format of the visual to make it easier to read, as well as adjust the X and Y axes.

<img src="https://i.imgur.com/bGhDEKL.png" height="80%" width="80%" alt="Format Options"/>

### Trellis layout

I can use the Trellis layout to split one visual into several smaller ones, with one for each value of a field, such as each host.

<img src="https://i.imgur.com/cgOHhce.png" height="80%" width="80%" alt="Trellis Options"/>

### The finished dashboard

Once I have adjusted all my visuals, I can save them to a dashboard. I simply click the "Save As" button and fill out the finishing fields from there. Here is what the dashboard looks like. Again, I am using mock information to create these visuals.

<img src="https://i.imgur.com/Bp2yEWN.png" height="80%" width="80%" alt="Splunk Dashboard"/>

## Final Thoughts

Dashboards and visualizations are critical for monitoring an organization's environment, whether the team is watching the network or watching for security threats. This project gave me practice building searches, refining visualizations, and developing dashboards using Splunk.

In a real-world scenario, I would collaborate with my team to create optimized searches and tuned dashboards that deliver actionable insights.

# Flipkart Customer Satisfaction Analysis | Power BI Dashboard

An interactive 2-page Power BI dashboard that analyses customer satisfaction (CSAT) for Flipkart customer support, to find which channels, issue types and response times affect customer ratings.

## Business Question
Why are some customers unsatisfied, and where should the support team focus to improve CSAT?

## Dataset
- Source: [(https://drive.google.com/file/d/1IYrxascvIpR-ceFGKHQZ3XBNEzo6-qX5/view?usp=sharing)]
- 86K customer survey responses
- Key columns: channel_name, category, sub-category, agent shift, tenure bucket, supervisor, manager, response time, CSAT score

## Tools Used
Power BI, DAX, Power Query (data cleaning)

## Dashboard Pages
1. **Overview:** KPI cards, CSAT by category, channel, agent shift and agent experience
2. **Team Performance:** CSAT by manager and supervisor, channel x shift heatmap, rating distribution, CSAT by response time

## DAX Measures
- Total Responses
- Average CSAT
- Satisfied Customers (rating 4 or 5)
- Satisfaction Rate (Satisfied Customers / Total Responses)

## Slicers
Category, Agent Shift, Channel Name and Date, so any segment can be filtered across both pages.

## Key Findings
- Average CSAT is 4.24 and the satisfaction rate is 82.46%.
- CSAT falls as response time increases: 4.51 within 2 minutes vs 3.71 after 4 hours.
- Email has the lowest CSAT (3.90), compared to Inbound (4.25) and Outcall (4.27).
- The "Others" category has the lowest CSAT (3.43).
- Email tickets in the Morning and Afternoon shifts score lowest (3.82 and 3.85).
- On Job Training agents have the lowest CSAT (4.15), but the gap across tenure groups is small.
- CSAT is similar across managers and supervisors (supervisors range from 4.01 to 4.36).

## Recommendations
- Reduce first-response time, especially for tickets waiting more than 1 hour.
- Review Email handling (response process and training), mainly in Morning and Afternoon shifts.
- Check what falls under the "Others" category and create proper categories for those issues.
- Provide extra support for new agents during on-job training.

## Screenshots
![Overview](screenshots/overview.png)
![Team Performance](screenshots/team_performance.png)

## Files
- flipkart_csat_dashboard.pbix: Power BI file
- flipkart_csat_dashboard.pdf: Dashboard export
- screenshots/: Dashboard images

## Note
Insights are based on the overall data. Filtering with slicers will change the numbers shown in the charts.

## Author
Sonal | [LinkedIn](https://linkedin.com/in/sonal-chauhan-457946297) | [GitHub](https://github.com/SonalJC)

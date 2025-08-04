# Stock Dashboard Analysis

## Introduction
As someone who is interested in stock performance and tracking them daily, I needed a centralized location to look at trends and more importantly, watch performance. Especially for Stocks that I had an Investment in. This information is available anywhere on the web, but I found that when looking for daily performance, these metrics were scattered.

Enter this project! It's a more condensed version of vital information and easy to get quality insights at a glance. It also has all the information in one place so no need to go searching to get the numbers.
I wanted a place where I could, at a glance, analyze trends, get the current Values of a stock and see it's performance over a time period.

### Report Link
[Stock Dashboard Report](https://app.powerbi.com/view?r=eyJrIjoiYTQzNWM2ZGMtZjcyZS00YzY0LWI4ODItODY4ZmQwZTQyZWY4IiwidCI6ImRmNWVjYzFhLWFkZGItNGQ0Mi04MDg1LTUyODNiZTk1YzYxMCJ9)

## Objectives to complete

There were a few objectives I wanted to complete with this Dashboard that I had to keep in mind during construction:

1. Can there exist a quick and easy to see Dashboard to check a stocks performance?
2. Would I be able to change this Dashboard for any Stock and make it Dynamic?
3. Can it pull in the Closing Values for a period over time?
4. Would it Update with the most up to date numbers and display them in an easy to read manner?
5. Could I keep it simple and make it so anybody can use to not overwhelm the User with information?

## Skills Showcased
This Project contains many skills that used a lot of the key features found in Power BI. Below is a list of ones used:

- **Dashboard Design:** A layout with a simple design that is appealing, both visually and intuitively, that best tell the data story.
- **API Connection:** Connected to the Finnhub API to pull in all the Stock Market Data that was needed
- **M Language:** Wrote Code to handle data that was pulled via API. Transformed into JSON format for manipulation into tables.
- **Data Transformation (ETL) with Power Query:** Scrubbed, molded and prepared the raw data for analysis by flipping data types, expanding Records into Tables and creating new columns where necessary.
- **Explicit Measures:** Created Measures that derived key insights and used them in conjunction Graphs to plot important information such as the Closing Amount and Stock Volume.
- **Visualizations Utilized:**
    - **Core Charts:** Employed Column, Line and Candlestick Charts to compare the Closing Amount of stocks and to track the trends over time.
    - **KPI Cards:** Cards were employed to display basic data, such as the Company Title and Overview.
- **Interactive Features:**
    - **Slicers:** Used to dynamically filter the Report by time period.
    - **Parameter:** Employed a Parameter to make this Dashboard dynamic and load in information on any stock
---

## Dashboard Overview (Stock Dashboard)
This dashboard consolidates all the information into a single focused page which is designed to give even the most casual of investors a great insight using the most vital information on a stock all at a glance. Insights are displayed in easy to read visuals rather than being spread out in multiple places over complicated convoluted Visuals.

![Reddit Dashboard](/Images/Reddit%20Dashboard%20New.png)

This page will act as the Users concise landing page providing all necessary information for the current stock that is chosen to be displayed. It's used to show the key performance indicators (KPI's) such as Today's Close, Analyst Price, Market Cap and the 52 Week High/Low Values. It can also display a Volume Calculation via a Bar Chart (takes in the Volume and Filters based on the Date selected on the Slicer) and can compare the Closing amount and see the trends across different months/days. This is designed to give a clear and efficient overview at a glance.

---

### Conclusion
This project really tested me and pushed my knowledge to it's boundaries. There was a lot involved in here and required a lot of different skills to use to make it functional. I was encouraged to get hands on with M Language to complete this, when previously I had only done some light work with it. I also has to connect with an API and learn how to use which was a new experience which tested me.
Dashboard Design was a challenge, as I had to make it in such a way that it would be easy for anyone to use and not overwhelming to look at. Which was a main goal.

### Closing Remarks
Overall, looking back on the objectives set out at the start of the project, I think I completed them all while also testing myself and learning a lot along the way. I made this Dashboard; 1. Quick and easy to check a stocks performance, 2. Able to make the Dashboard dynamic, 3. Can pull in the Closing Values over a period of time, 4. Easy to read and making it have up-to-date values, 5. Made it simple so anybody could use it.
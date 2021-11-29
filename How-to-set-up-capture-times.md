In the ITHI project, the metrics M4 M6 and M8 aim at understanding DNS usage. They are computed by aggregating capture from multiple sources. Each of these sources is a network operator, managing a DNS recursive resolver. If you have volunteered to be one of these sources, thank you! Hopefully, the following rules will help you setting up the capture in a useful way:

 * Set up a capture script to run once a day on each selected instance

 * Pick a different time each day to run the script

 * Each of these capture sessions should try capture one million transactions.

These rules are designed to minimize statistical bias. We are concerned with three kinds of bias:

 1) Internet usage is probably different in different locales. For example, people in Germany are significantly more likely to access names in the ".de" domain than people in India.

 2) Internet usage is different when people are working and when they are just enjoying the Internet. For example, we are more likely to see erroneous request for the ".corp" string from people at work than from people at home.

 3) Internet usage may vary based on the day of the week. For example, people are more likely to watch movies or ballgames during weekends than during week days.

We are addressing the locality bias by recruiting volunteers in many countries and regions. But in each of these volunteers to capture as much as possible the variations between different hours of the day (working or leisure) and different days of the week (workdays and weekends).

When you are writing the capture script, create files that identify the organization, the server instance and the date of the capture, such as "example-nw17-2018-04-01.csv".
# As a journalist, I want to scan RSS feeds to locate new and interesting activity.

The following details support this story:

1) scan selected RSS feeds every 12 - 24 hrs; 

2) store everything encountered; 

3) compare the docket nos eg (YY-cc-NNNNN) in the most most recent results against those of prior ones; 

4) email to the user anything not previously seen + anything the user expresses interest in.


This suggests some additional details:

1. There's a master list of RSS feeds to consume.

2. Because an RSS feed can include history, it's not clear how much history this app needs to retain above and beyond the RSS feed.

3. Filtering by docket number is an interesting feature because it looks at the RSS content in some depth.


We'll set the email aside for a moment. Even for breaking news, we have a problem of polling the RSS source and the associated latency issue. If we poll every 12 hours, then we have a built-in 12-hour latency in notification.
If, on the other hand, the user runs an app twice a day, they'll get notifications when they're running the app and ready to take action.
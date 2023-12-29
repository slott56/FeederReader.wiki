The data is available for 24 hours.

This means daily polling. For reliability, polling two times each day is better.

The data is then cached to accumulate a longer, more complete historical feed.

The accumulated data's dimensions include 

- District and Feed (rss_outside vs. readyDockets)
- date-time
- docket
- parties title

Right now, the descriptions and links don't seem to be filter criteria, they seem to be attributes.

# General Flow

The raw RSS data is examined to extract `Item` records. The Feed, Channel and Item data are used
to create persistent storage with the following directory for a feed.
This is `{url.hostname}/{url.path.stem}/{channel.date}/{channel.time.hour}`.

- `ecf.dcd.uscourts.gov/rss_outside/YYYYMMDD/HH/`

  - `host/stem/YYYYMMDD/HH/items.nlj` file has the `Item` records. There will be about 1000 items in each file.

  - `host/stem/YYYYMMDD/HH/channel.json` has the `Channel` record. This has the publication date and title.

  - `host/stem/YYYYMMDD/HH/headers.json` file has the headers from the response.

# Rendering

The top-level index.html page lists the available index pages and status.

Each index page will have a /dimension/index.html page listing the top-level values. All the Districts, All the Dockets, All the Dates, All the Parties.

These are built by scanning the historical record from (say) 90 days ago and creating the index pages.

```bash
/index.html
/districts/
/districts/index.html -> index_1.html
/districts/cdc/
/districts/cdc/index.html  # sequential by date.
/districts/nyed/
/districts/nyed/index.html
/dockets/
/dockets/index.html -> index_1.html
/dockets/15-cv-00791/
/dockets/15-cv-00791/index.html -> index_1.html
/dates/
/dates/index.html -> index_1.html
/dates/yyyy/
/dates/yyyy/index.html -> index_1.html
/dates/yyyy/mm/
/dates/yyyy/mm/index.html -> index_1.html
```

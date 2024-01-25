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

There are four operations

-  Cleaner
-  Reader
-  Filter
-  Writer

## Cleaner

Using the top-level directory name (which is based on the date created) delete old directories.

## Reader

The raw RSS data is examined to extract `Item` records. The interesting `USCourtItem` has the docket and parties parsed.
This is joined with Channel title and link to create an (item, channel) pair.

Note that each "filing" is a separate docket item. Multiple times each day, docket items ("filings") are added. The writer
will accumulate all of the individual items.

The directory tree has the following structure `{item.date}/{item.time.hour}/items.json`.

Each `items.json` file is a sequence of (item, channel) pairs that are unique.
The process is to load the JSON docs, create a set.
If the item is in the set, do nothing.

If the item is not in the set, add it to the set.
Convert the set back to a (sorted) list and persist the revised set.

## Filter

The cache is examined for new items that match docket strings provided in the configuration file used by all of these applications.
This file identifies specific dockets for which each filing is interesting.

A "history" of filter notifications is kept. New filings -- not in the history -- are sent as notifications and added to the history.

The notifications can be a simple notification log or individual notification emails for each change that will create new history.
An SMTP handler is available when running outside AWS.
An SNS handler is available for running inside AWS.

## Writer

The top-level index.html page lists the available index pages and status.

Each index page will have a /dimension/index.html page listing the top-level values. All the Districts, All the Dockets, All the Dates, All the Parties.

These are built by scanning the historical record from (say) 90 days ago and creating the index pages.

```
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

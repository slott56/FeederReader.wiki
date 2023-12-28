# Interesting Dockets

The configuration includes the following:

```csv
docket_no,district
16-cv-07161,nyed
16-cv-01557,nyed
18-cv-00979,nyed
17-cv-06331-ARR-CLP,
```

The idea is that we have specific dockets that are part of a feed.

# Feeds

Here's a list of RSS feeds.

```python
        "https://ecf.dcd.uscourts.gov/cgi-bin/rss_outside.pl",
        "https://ecf.nyed.uscourts.gov/cgi-bin/readyDockets.pl",
        ## "https://ecf.cacd.uscourts.gov/cgi-bin/rss_outside.pl",
        ## "https://ecf.nysd.uscourts.gov/cgi-bin/rss_outside.pl",
```

# Feed Parsing

```xml
<rss xmlns:blogChannel="http://backend.userland.com/blogChannelModule" version="2.0">
<channel>
<title>District of Columbia - Recent Entries</title>
<link>https://ecf.dcd.uscourts.gov</link>
<description>Docket entries of type: all</description>
<lastBuildDate>Thu, 28 Dec 2023 20:19:15 GMT</lastBuildDate>
<item>
<title>1:23-cv-02700 TORRES v. AGENCY FOR INTERNATIONAL DEVELOPMENT et al</title>
<link>https://ecf.dcd.uscourts.gov/cgi-bin/DktRpt.pl?259880</link>
<description>[~Util - Set/Reset Deadlines] </description>
<guid isPermaLink="true">https://ecf.dcd.uscourts.gov/cgi-bin/DktRpt.pl?259880&38</guid>
<pubDate>Thu, 28 Dec 2023 20:19:07 GMT</pubDate>
</item>
```

Content is the last 24 hours of activity.

Each feed is a fairly complex XML document.
The entries have the following attributes:

```
    title: str
    link: str
    description: str
    pubDate: str
```

The title must be expanded to extract docket and names.

```
    title: str
    link: str
    description: str
    pubDate: str
    # derived data...
    docket: str
    parties_title: str
```

Here's an example that serves as a test case:

```python
    >>> data = [
    ... SourceRSS(
    ...    title='1:15-cv-00791 SAVAGE  v. BURWELL et al',
    ...    link='https://ecf.dcd.uscourts.gov/cgi-bin/DktRpt.pl?172013',
    ...    description='[Reply to opposition to motion] (<a href="https://ecf.dcd.uscourts.gov/doc1/04516660233?caseid=172013&de_seq_num=555" >137</a>)',
    ...    pubDate='Thu, 05 Jul 2018 06:26:07 GMT'
    ... ),
    ... ]
    >>> title_transform(data)
    [ExpandedRSS(title='1:15-cv-00791 SAVAGE  v. BURWELL et al', link='https://ecf.dcd.uscourts.gov/cgi-bin/DktRpt.pl?172013', description='[Reply to opposition to motion] (<a href="https://ecf.dcd.uscourts.gov/doc1/04516660233?caseid=172013&de_seq_num=555" >137</a>)', pubDate='Thu, 05 Jul 2018 06:26:07 GMT', docket='15-cv-00791', parties_title='SAVAGE  v. BURWELL et al')]
```

# Local Paths

We can cache data locally. It makes sense to build a Path from today's date and the base name of the URL.
The default format is "%Y%m%d" to transform the date to a YYYYmmdd string.
An alternative can be ""%Y%W%w" to create a  YYYYWWw string, where WW is the week of the year and w is the day of the week.

```python

    >>> from rss_status import path_maker
    >>> import datetime
    >>> now = datetime.datetime(2018, 9, 10)
    >>> str(path_maker("https://ecf.dcd.uscourts.gov/cgi-bin/rss_outside.pl", now))
    '20180910/dcd'
```

This provides a handy name for saving the content of this feed on a given date. 
This allows comparisons to look for additions, changes, and deletions.

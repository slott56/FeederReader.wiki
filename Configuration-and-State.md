# Feeds

Here's a list of RSS feeds.

```python
        "https://ecf.dcd.uscourts.gov/cgi-bin/rss_outside.pl",
        "https://ecf.nyed.uscourts.gov/cgi-bin/readyDockets.pl",
        ## "https://ecf.cacd.uscourts.gov/cgi-bin/rss_outside.pl",
        ## "https://ecf.nysd.uscourts.gov/cgi-bin/rss_outside.pl",
```

# Feed Parsing

Each feed will have entries with RSS properties:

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

# Paths

Build a Path from today's date and the base name of the URL.
The default format is "%Y%m%d" to transform the date to a YYYYmmdd string.
An alternative can be ""%Y%W%w" to create a  YYYYWWw string, where WW is the week of the year and w is the day of the week.

```python

    >>> from rss_status import path_maker
    >>> import datetime
    >>> now = datetime.datetime(2018, 9, 10)
    >>> str(path_maker("https://ecf.dcd.uscourts.gov/cgi-bin/rss_outside.pl", now))
    '20180910/dcd'
```
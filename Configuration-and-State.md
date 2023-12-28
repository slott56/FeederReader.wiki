Here's a list of RSS feeds.

```python
        "https://ecf.dcd.uscourts.gov/cgi-bin/rss_outside.pl",
        "https://ecf.nyed.uscourts.gov/cgi-bin/readyDockets.pl",
        ## "https://ecf.cacd.uscourts.gov/cgi-bin/rss_outside.pl",
        ## "https://ecf.nysd.uscourts.gov/cgi-bin/rss_outside.pl",
```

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
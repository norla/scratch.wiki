Query date range:
```
_search?q=dateCreated:[2016-01-06+TO+2016-01-07]
```

Term query:
```
_search?q=headline:hej
```

Specific fields:

```
_search?q=headline:hej&_source=publishDate
```
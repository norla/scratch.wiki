Query date range:
```
GET /index_name/index_type/_search?q=dateCreated:[2016-01-06+TO+2016-01-07]
```

Term query:
```
GET /index_name/index_type/_search?q=headline:hej
```

Specific fields:

```
https://es-route-xpr-ursula-production.internal.ohoy.io/content-3/standard-article/_search?q=headline:hej&_source=publishDate
```
That link is going to be a requirement for each TR documents published on or after 1 Oct 2017:

```
<link rel="canonical" href="https://www.w3.org/TR/@@shortname@@/">
```

Respec and bikeshed are already adding that link to the generated documents.

For the documents published before that date, the canonical link will be available via a HTTP header:
```
Link: <https://www.w3.org/TR/@@shortname@@/>;rel="canonical"
```

Reference:
- https://lists.w3.org/Archives/Public/spec-prod/2017JanMar/0008.html
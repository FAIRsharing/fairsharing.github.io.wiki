a1.  Getting list of available types:
```
{
  __schema {
    types {
      name
    }
  }
}
```

a2.  Getting a list of available queries:
```
{
  __type(name: "Query") {
    name
    fields {
      name
    }
  }
}

```
Here are some examples to interact with the Oriole API. 

## Retrieval (GET)

### Retrieval all records

```{bash}
curl -D - -w '\n' -X GET \
  'http://lara-test.library.jhu.edu/oriole/resources'  \
  -H 'x-okapi-tenant: diku'
```



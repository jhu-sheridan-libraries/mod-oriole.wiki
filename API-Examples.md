Here are some examples to interact with the Oriole API. 

## Retrieval (GET)

### Retrieval all records

```
curl -X GET \
  'http://oriole-test.library.jhu.edu:9130/oriole-resources'  \
  -D - -w '\n' -H 'x-okapi-tenant: diku'
```



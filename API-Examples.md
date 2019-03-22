Here are some examples to interact with the Oriole API. 

## Retrieval (GET)

### Retrieval all records

```{bash}
curl -D - -w '\n' -X GET \
  'http://oriole-test.library.jhu.edu:9130/oriole-resources'  \
  -H 'x-okapi-tenant: diku'
```



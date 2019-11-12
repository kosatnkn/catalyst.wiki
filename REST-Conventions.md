`Catalyst` follows following conventions when creating and maintaining REST endpoints. These are not hard written rules, rather the summary of best practices that will enable building of cleaner, concise and more maintainable REST APIs.

**Get All**
```url
[GET] /samples
```

**Get by Id**
```url
[GET] /samples/{id}
```

**Get by Filter**
```url
[GET] /samples?filters={"field1":"value1", "field2": "value2", ...}
```
> The `filter` is a serialized JSON object that can be mapped to a filter object in the service

**Create**
```url
[POST] /samples
```

**Edit**
```url
[PUT] /samples/{id}
```

**Delete**
```url
[DELETE] /samples/{id}
```
## Search and Print

### Prettify
```
jq . file.json
```

### Filters to retrieve all or one index
```
jq .order.items.[].price file.json
jq .order.items.[0].price file.json
```

### Functions, such as keys, length, min/max, select, map，and test with regular expressions
```
jq '.order | keys' file.json
jq '.order.items.[] | length' file.json
jq '[.order.items.[].price] | max' file.json
jq '.order.items.[] | select(.price > 1)' file.json
jq '[.order.items.[].price] | map(. * 1.045)' file.json
jq '.order.items.[] | select( .description|test("^TV.") )' file.json
```

## Transform




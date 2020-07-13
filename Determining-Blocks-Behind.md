The vulcanize database is typically a little behind the head of the chain - as the transforming and extracting of diffs is not instantaneous. 

To determine how far back you can run this GraphQL query:

```
query MyQuery {
    allHeaders(last: 1) {
        nodes {
            blockNumber
        }
    }
    allStorageDiffs(condition: {checked: true}, last: 1) {
	nodes {
            blockHeight
        }
    }
}
```

Which will give a response like this

```
{
  "data": {
    "allHeaders": {
      "nodes": [
        {
          "blockNumber": "10451746"
        }
      ]
    },
    "allStorageDiffs": {
      "nodes": [
        {
          "blockHeight": "10451666"
        }
      ]
    }
  },
  "meta": {
    "graphqlQueryCost": 1
  }
}
```

The difference between the allHeaders blockHeight and the allStorageDiffs blockHeight is how far we are behind.


### Return transaction hash with given transaction tag

Explore transaction hash with the given transaction tag. This would return a transaction hash list.

> Tag is 27-[trytes](https://docs.iota.org/docs/dev-essentials/0.1/references/tryte-alphabet) characters, e.g. `POWEREDBYTANGLEACCELERATOR9`

```
GET /tag/<transaction tag>/hashes
```

#### Response

```json
[
  "JDXAQAWQQKCYHEJXDJQAVQIJM9NBRF9ZNL9DVNJQVRVSENYPEN9XLZP9SIFVHUDIPOVOPLJLLJUY99999",
  "JDXAQAWQQKCYHEJXDJQAVQIJM9NBRF9ZNL9DVNJQVRVSENYPEN9XLZP9SIFVHUDIPOVOPLJLLJUY99999"
]
```

#### Sample

```shell
$ curl http://node.deviceproof.org:5566/tag/POWEREDBYTANGLEACCELERATOR9/hashes \
    -X GET

[
  "JDXAQAWQQKCYHEJXDJQAVQIJM9NBRF9ZNL9DVNJQVRVSENYPEN9XLZP9SIFVHUDIPOVOPLJLLJUY99999",
  "JDXAQAWQQKCYHEJXDJQAVQIJM9NBRF9ZNL9DVNJQVRVSENYPEN9XLZP9SIFVHUDIPOVOPLJLLJUY99999"
]
```

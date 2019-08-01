### Return a pair of tips

Get two tips by calling getTransactionToApprove. This would return a list of two transaction hashes in json format.

```
GET /tips/pair
```

#### Response

```json
{
  "trunkTransaction": "FKGQZGL9XEBCVATEOQNXPSAC9RZVDLMKXSRMDVXBRHWEUESVIKNSLIQZRTOMHOEBDEAYFZOIBRGP99999",
  "branchTransaction": "VTD9QXMMKDPAUSWZNWIFZFNAMEFXBNCBKDNWIB9POVXTGNPCTHQCVYXADKBQNOJFSLURMFZPDPJH99999"
}
```

#### Sample

```shell
$ curl http://node.deviceproof.org:5566/tips/pair \
    -X GET

{
  "trunkTransaction": "FKGQZGL9XEBCVATEOQNXPSAC9RZVDLMKXSRMDVXBRHWEUESVIKNSLIQZRTOMHOEBDEAYFZOIBRGP99999",
  "branchTransaction": "VTD9QXMMKDPAUSWZNWIFZFNAMEFXBNCBKDNWIB9POVXTGNPCTHQCVYXADKBQNOJFSLURMFZPDPJH99999"
}
```

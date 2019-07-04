### Generate an unused address

Generate and return an unused address from the seed. An unused address means the address does not have any transaction with it yet.

```
GET /address
```
#### Response

```json=
{
  "address": ["TGYNOYSQBEXICMVAMLJSBBKUCWNMVLRLLBGYLAAIJSFIMEGAOGRXTMILPOXNYMWAL9XTONTO9BOOA9999"] 
}
```

#### Sample

```shell
$ curl http://node.deviceproof.org:5566/address \
    -X GET

{
  "address": [
    "JFTON9DYPETJJ9BGBJMJQPCIXEPPGIGHIEVHPFHZQ9PMZFYOEPCO9TPPJZZTJBHNRFVDAOJZSY9GQEJIZ"
  ]
}
```

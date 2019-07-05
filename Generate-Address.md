### Generate an unused address

Generate and return an unused address from the seed. An unused address means the address does not have any transaction with it yet.

```
GET /address
```

#### Response

```json
[
  "TGYNOYSQBEXICMVAMLJSBBKUCWNMVLRLLBGYLAAIJSFIMEGAOGRXTMILPOXNYMWAL9XTONTO9BOOA9999",
  "CFJITMBJXDGTOGJNRKEJTTOGCCPB9AMKOPZZONKAXYUWOEPAGRAWAPQYJIHWZI9KYWZHZOZCVCPZ99999"
]
```

#### Sample

```shell
$ curl http://node.deviceproof.org:5566/address \
    -X GET

["TGYNOYSQBEXICMVAMLJSBBKUCWNMVLRLLBGYLAAIJSFIMEGAOGRXTMILPOXNYMWAL9XTONTO9BOOA9999"]
```

### Publish Masked Authenticated Message

> ⚠️ This is an `Experimental API`, it might be changed in the future, you shall not use them in the production.

Masked Authenticated Message let you create a channel and publish message stream within. In this API, tangle-accelerator provides user ability to create a unique channel and broadcast a message which is capable more than one transaction length. After the mam bundle is wrapped up, tangle-accelerator will broadcast it to the tangle and return the bundle hash and channel id back to users.  **Header of Content-Type with `application/json` is required.**

```
POST /mam
```

#### Parameters

All inputs are optional, tangle-accelerator would still send a transaction even with some inputs are not provided.

| Name           | Type    | Description                                                                                                    |
| -------------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| prng           | integer | **Optional.** A 81 long Trytes used for mam channel generation.                                                         |
| message        | string  | Message payload of the MAM packet in ASCII.                                                     |
| channel_ord    | integer | **Optional.** Specify the channel order. 0 by default.                                                 |

#### Sample Input

```
{
  "prng": "JDXAQAWQQKCYHEJXDJQAVQIJM9NBRF9ZNL9DVNJQVRVSENYPEN9XLZP9SIFVHUDIPOVOPLJLLJUY99999",
  "message": "Hello World!",
  "channel_ord": 0,
}
```

#### Sample Response

```json=
{
 
 "channel":"TDZSTWLNTKQSTPEKEPDHIXBECECXIAPQFAXBUJCQC9VPNUOHQAZAYECQFIN9SQSWFCHLDTCZJOJPQWZJS",
 
 "bundle_hash":"MBY9ODOP9ESYFDLJTDDQL9SFYRCHT9GEUTCEKB9NTDTUJHQZT9IIJXYAZ9LREZYJJBVQFK9ACXEKQYRUX"
}
```

#### curl Example

```shell
$ curl http://node.deviceproof.org:5566/mam/ \
    -X POST \
    -H 'Content-Type: application/json' \
    -d '{"prng": "JDXAQAWQQKCYHEJXDJQAVQIJM9NBRF9ZNL9DVNJQVRVSENYPEN9XLZP9SIFVHUDIPOVOPLJLLJUY99999","message": "Hello World!","channel_ord": 0}'

```

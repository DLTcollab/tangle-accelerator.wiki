### Publish Masked Authenticated Message

> ⚠️ The change of `Experimental API` might be occurred in the future.

Masked Authenticated Message let you create a channel and publish message stream within. In this API, tangle-accelerator provides user ability to create a unique channel and broadcast a message which is capable more than one transaction length. After the mam bundle is wrapped up, tangle-accelerator will broadcast it to the tangle and return the bundle hash and channel id back to users.  **Header of Content-Type with `application/json` is required.**

```
POST /mam/send
```

#### Parameters

All inputs are optional, tangle-accelerator would still send a transaction even with some inputs are not provided.

| Name           | Type    | Description                                                                                                    |
| -------------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| x-api-key           | string | **Optional.** API token for Alfred.                                                         |

| message        | string  | Message payload of the MAM packet in ASCII.                                                     |
| order          | integer | **Optional.** Specify the channel order. 0 by default.                                                 |

#### Sample Input

```
{
	"x-api-key": "3bff60110c9f0e40628031b16dfefe2eb45a6b0c2237b49ef5109f9aa8eb19a8",
	"data": {
		"seed": "QBFXQETKSHDYPFUDO9ILVCAVQIXOHXKCECZYFLPBNVIX9JUXQZJE9URQEEUWPWYZOIACTCGZX9IDIODCA",
		"message": "this is testing message"
	},
	"protocol": "MAM_V1"
}
```

#### Sample Response

```json=
{
	"bundle_hash": "KDDZYLEUAFQGNZRU9GIXCW9GDSVWQDEXYHEBUKPHNVGHTHIG9INQALJSBVPHSBLAOKAGYZHQEKKXDVINA",
	"chid": "9UISEXBYMDSXOHRRWBHAFOI9TLEZZCOQXTQO9KVBDGGHCP9ITEOQRAGUKXWFTEWLWMUKFLN9IWFFYCXZM",
	"msg_id": "IONONZOXVGTNGVEOCXPUI"
}```

#### curl Example

```shell
$ curl node.deviceproof.org:5566/mam/send \
    -X POST \
    -H 'Content-Type: application/json' \
    -d '{"x-api-key": "3bff60110c9f0e40628031b16dfefe2eb45a6b0c2237b49ef5109f9aa8eb19a8","data": {"seed": "QBFXQETKSHDYPFUDO9ILVCAVQIXOHXKCECZYFLPBNVIX9JUXQZJE9URQEEUWPWYZOIACTCGZX9IDIODCA","message": "this is testing message"},"protocol": "MAM_V1"}'

```

### Receive Masked Authenticated Message

In this API, tangle-accelerator provides user ability to fetch all messages under a unique channel. This API will return the ID of next channel (chid1).  **Header of Content-Type with `application/json` is required.**

```
POST /mam/recv
```

#### Parameters

All inputs are optional, tangle-accelerator would still send a transaction even with some inputs are not provided.

| Name           | Type    | Description                                                 |
| -------------- | ------- | ----------------------------------------------------------- |
| chid           | string  | The channel ID the message exist in.                        |
| protocol       | string  | The protocol the current request used.                      |

#### Sample Input

```json=
{
	"data_id": {
		"chid": "9UISEXBYMDSXOHRRWBHAFOI9TLEZZCOQXTQO9KVBDGGHCP9ITEOQRAGUKXWFTEWLWMUKFLN9IWFFYCXZM"
	},
	"protocol": "MAM_V1"
}
```

#### Sample Response

```json=
{
	"payload": ["this is testing message"]
}
```

#### curl Example

```shell
$ curl http://node.deviceproof.org:5566/mam/recv \
    -X POST \
    -H 'Content-Type: application/json' \
    -d '{"data_id": {"chid": "9UISEXBYMDSXOHRRWBHAFOI9TLEZZCOQXTQO9KVBDGGHCP9ITEOQRAGUKXWFTEWLWMUKFLN9IWFFYCXZM"},"protocol": "MAM_V1"
}'
```

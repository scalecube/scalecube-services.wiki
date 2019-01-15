Basically, all the requests handling proceed under the WS protocol so it's impossible to observe the stream behaviour upon the RS protocol is used so the following actions were done:
* Foreign library implementation > [Rsocket.io](http://rsocket.io/) / [GIT](https://github.com/rsocket/rsocket#rsocket-protocol)
* Improvements for scalecube sandbox client > [JS](https://github.com/scalecube/scalecube.github.io/blob/6db78a5f6f306226072060b0bbbd6784fdf54454/api-sandbox/services/RSocketTransport.js#L66)

**Request example:**

```json
{
	"data":{},
        "metadata":{
        "q":"someQualifier"
        }
}
```

where:

| Param   | Required | Description |
| -------- | ----------- | ----------- |
| metadata | Required | colects object "q" |
| q | Required | qulifier to identify an entrypooint | 
| d | Required | request data |

**Response example:**

```json
{
	"q": "/qualifier/req-resp",
	"sid": 1,
	"d": {
		"key": "value"
	}
}
```

and then followed the relevant stream complete signal:

```json
{
	"sid": 1,
	"sig": 1
}

```

where:

| Param   | Required | Description |
| -------- | ----------- | ----------- |
| q | Required | qualifier to identify an entry point | 
| sid | Required | stream identifier |
| sig | Optional | completion signal, no responses after given such type of response for the given stream ID |
| d | Optional | response data, except for completion response |



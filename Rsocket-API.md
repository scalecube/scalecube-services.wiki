Basically, all the requests handling proceed under the WS protocol so it's impossible to observe the stream behaviour upon the RS protocol is used so the following actions were done:
* Foreign library implementation > [Rsocket.io](http://rsocket.io/) / [GIT](https://github.com/rsocket/rsocket#rsocket-protocol)
* Improvements for scalecube sandbox client > [JS](https://github.com/scalecube/scalecube.github.io/blob/6db78a5f6f306226072060b0bbbd6784fdf54454/api-sandbox/services/RSocketTransport.js#L66)

**Request example:**

```json
{
        "metadata":{
        "q":"someQualifier"
        },
        "data":{
                 "key": "value"
               }
}
```

where:

| Param   | Required | Description |
| -------- | ----------- | ----------- |
| metadata | Required | colects object "q" |
| q | Required | qulifier to identify an entrypooint | 
| data | Required | request data |

**Response example:**

```json
{
        "data":{
                 "key": "value"
               },        
        "metadata":{
        "q": "/qualifier/req-resp"
        }
       
}
```

and then followed optional (for sandbox client) relevant stream [complete](https://github.com/scalecube/scalecube.github.io/blob/6db78a5f6f306226072060b0bbbd6784fdf54454/api-sandbox/services/RSocketTransport.js#L66) signal message:

```json
"Completed!"
```

where:

| Param   | Required | Description |
| -------- | ----------- | ----------- |
| data | Required | response data, except for completion response |
| metadata | Required | colects object "q" |
| q | Required | qulifier to identify an entrypooint | 


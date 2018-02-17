# elec/

Get the electricity bill of a dormitory for specified time period.

Please note that there is a slash (`/`) after `elec`.

## Usage

Simply send a `GET` request to `elec/`. There are some required arguments as shown in the following table.

| argument | type | details |
|----------|------|---------|
|`drxiaoqu`|`string`| Campus sequence number |
|`drlou`|`string`| Dormitory building name |
|`txtRoomid`|`string`| Dormitory room number |
|`dxdateStart_Raw`| `number`| Unix timestamp of the start time of the time period |
|`dxdateEnd_Raw`|`number`| Unix timestamp of the end time of the time period |

## Error Codes

| status | reason |
|--------|--------|
| `400`  | The server cannot find all required parameters in request body or query string |
| `502`  | Remote server error (the remote server returns an error which cannot be handler by this server); Unknown response from the remote server |
| `504`  | Remote server timeout |

## Response Data Format

### On Error

```@JSON
{
  status: {number} errorCode,
  msg: {string} errorMessage
}
```

### On Success

```@JSON
{
  payments: [
    {
      roomID: {string} roomID, // e.g. "01010110"
      time: {string} timestampOfThisRecord, // e.g. "2018-2-2 15:05:27"
      account: {string} account, // e.g. "101010",
      roomName: {string} roomName, // e.g. "1-0110"
      money: {string} money // e.g. "10.00"
    },
    ...
  ],
  consumptions: [
    {
      date: {string} timeStampOfThisRecord, // e.g. "2018-2-6 23:57:03",
      paymentUse: {string} paymentUse, // e.g. "0.11"
      subsidyUse: {string} subsidyUse, // e.g. ""
      sumUse: {string} sumUse, // e.g. "0.01"
      paymentBalance: {string} paymentBalance, // e.g. "22.62"
      subsidyBalance: {string} subsidyBalance, // e.g. "0.00"
      sumBalance: {string} sumBalance // e.g. "22.62"
    },
    ...
  ]
}
```

## Cache

`elec/` uses "cache" to improve performance. The cache expires in 3 minutes (by default) and then update when someone performs a query.

To tune the TTL for the cache of `elec/`, you can modify `elec.cacheTTL`, which is seconds based, in the config file `/api/services/node_modules/capture/Config.js`.

## Sample

### Request

```@JavaScript
$.ajax({
  url: 'https://example.com/elec/',
  method: 'GET',
  data: {
    drxiaoqu: "01",
    drlou: "1号楼",
    txtRoomid: "0110",
    dxdateStart_Raw: (new Date()).getTime() - 1000 * 3600 * 24,
    dxdateEnd_Raw: (new Date()).getTime()
  },
  error: onErrorHandler,
  success: onSuccessHandler
});
```

or

```@JavaScript
let campus = "01";
let building = "1号楼";
let roomID = "0110";
$.get(`https://example.com/elec/?drxiaoqu=${campus}&drlou=${building}&txtRoomid=${roomID}&dxdateStart_Raw=${(new Date()).getTime() - 1000 * 3600 * 24}&dxdateEnd_Raw=${(new Date()).getTime()}`, function(data, status){
  // Do something here
});
```
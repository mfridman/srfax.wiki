See the official [Get_Fax_Outbox](https://www.srfax.com/api-page/get_fax_outbox/) docs for more info.

***

This methods accepts options via `OutboxOptions`:

```go
opts := srfax.OutboxOptions{
	Period:          "RANGE",    // ALL|RANGE
	StartDate:       "20170101", // YYYYMMDD
	EndDate:         "20171231", // YYYYMMDD
	IncludeSubUsers: "Y",        // "Y" will include all usage by sub users of the account
}
```

On a brand new account, no usage, the response from `client.GetFaxOutbox()` will be:

```json
{
  "Status": "Success",
  "Result": []
}
```
Once you start using the service and send a few faxes the output will be:

```json
{
  "Status": "Success",
  "Result": [
    {
      "FileName": "20180220191647_45|383721942",
      "SentStatus": "Sent",
      "DateQueued": "20180220211647",
      "DateSent": "Feb 20/18 09:16 PM",
      "EpochTime": "1519183007",
      "ToFaxNumber": "16476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": "",
      "Subject": "",
      "Pages": 1,
      "Duration": 1,
      "Size": 27152
    },
    {
      "FileName": "20180220191005_64|383721600",
      "SentStatus": "Sent",
      "DateQueued": "20180220211005",
      "DateSent": "Feb 20/18 09:10 PM",
      "EpochTime": "1519182627",
      "ToFaxNumber": "16476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": "",
      "Subject": "",
      "Pages": 1,
      "Duration": 14,
      "Size": 19936
    },
    {
      "FileName": "20180219212116_66|383431036",
      "SentStatus": "Sent",
      "DateQueued": "20180219232116",
      "DateSent": "Feb 19/18 11:21 PM",
      "EpochTime": "1519104076",
      "ToFaxNumber": "16476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": "",
      "Subject": "",
      "Pages": 1,
      "Duration": 1,
      "Size": 19936
    }
  ]
}
```
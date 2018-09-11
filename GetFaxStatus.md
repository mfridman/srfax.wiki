See the official [Get_faxstatus](https://www.srfax.com/api-page/get_faxstatus/) docs for more info.

***

This method accepts a single argument, the `FaxDetailsID` which is a return value from a `QueueFax` or `ForwardFax` operation.

NOTE: this method can only be used for outbound (sent) faxes.
- otherwise will get error: `"Get_FaxStatus is for Outbound faxes only \/ "`

```go
resp, err := client.GetFaxStatus(383721942)
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp) // pretty print the output
```

Output:

```json
{
  "Status": "Success",
  "Result": {
    "FileName": "20180220191647_45|383721942",
    "SentStatus": "Sent",
    "DateQueued": "Feb 20/18 09:16 PM",
    "DateSent": "Feb 20/18 09:16 PM",
    "ToFaxNumber": "16476892276",
    "RemoteID": "",
    "ErrorCode": "",
    "AccountCode": "",
    "Pages": 1,
    "EpochTime": "1519183007",
    "Duration": 1,
    "Size": 27152
  }
}
```
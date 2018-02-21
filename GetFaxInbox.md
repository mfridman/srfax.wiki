See the official [Get_Fax_Inbox](https://www.srfax.com/api-page/get_fax_inbox/) docs for more info.

***

This methods accepts options via `InboxOptions`:

```go
opts := srfax.InboxOptions{
	Period:          "RANGE",    // ALL|RANGE
	StartDate:       "20170101", // YYYYMMDD
	EndDate:         "20171231", // YYYYMMDD
	ViewedStatus:    "UNREAD",   // UNREAD|READ|ALL
	IncludeSubUsers: "Y",        // "Y" will include all usage by sub users of the account
}
```

***

On a brand new account, no usage, the response from `client.GetFaxInbox()` will be:

```json
{
  "Status": "Success",
  "Result": []
}
```

Once you start using the service and receive a few faxes the output will be:

```json
{
  "Status": "Success",
  "Result": [
    {
      "FileName": "20180220191702-2200-1_1|383722048",
      "ReceiveStatus": "Ok",
      "Date": "Feb 20/18 09:17 PM",
      "CallerID": "6476892276",
      "RemoteID": "",
      "ViewedStatus": "N",
      "EpochTime": 1519183022,
      "Pages": 1,
      "Size": 28574
    },
    {
      "FileName": "20180220191046-3064-7_1|383721676",
      "ReceiveStatus": "Ok",
      "Date": "Feb 20/18 09:10 PM",
      "CallerID": "6476892276",
      "RemoteID": "6476892276",
      "ViewedStatus": "N",
      "EpochTime": 1519182646,
      "Pages": 1,
      "Size": 7236
    }
  ]
}
```
See the official [Get_Fax_Inbox](https://www.srfax.com/api-page/get_fax_inbox/) docs for more info.

***

```go
resp, err := client.GetFaxInbox()
if err != nil {
	log.Fatalln(err)
}
srfax.PP(resp)
```

On a brand new account, no usage, output would be:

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
      "FileName": "20180221122550-3112-4_1|383905882",
      "ReceiveStatus": "Ok",
      "Date": "Feb 21/18 02:25 PM",
      "CallerID": "8664920362",
      "RemoteID": "8664920362",
      "ViewedStatus": "N",
      "EpochTime": 1519244750,
      "Pages": 1,
      "Size": 27008
    },
    {
      "FileName": "20180220203333-1572-1_1|383726044",
      "ReceiveStatus": "Ok",
      "Date": "Feb 20/18 10:33 PM",
      "CallerID": "6476892276",
      "RemoteID": "",
      "ViewedStatus": "N",
      "EpochTime": 1519187613,
      "Pages": 1,
      "Size": 28556
    }
  ]
}
```

***

This methods accepts options via `InboxOptions`, example:

```go
opts := srfax.InboxOptions{
	Period:          "RANGE",    // ALL|RANGE
	StartDate:       "20170101", // YYYYMMDD
	EndDate:         "20171231", // YYYYMMDD
	ViewedStatus:    "UNREAD",   // UNREAD|READ|ALL
	IncludeSubUsers: "Y",        // "Y" will include all usage by sub users of the account
}
```

To get all unread inbox items for a single day:

```go
opts := srfax.InboxOptions{
	Period:       "RANGE",
	StartDate:    "20180220",
	EndDate:      "20180220",
	ViewedStatus: "UNREAD",
}
resp, err := client.GetFaxInbox(opts)
if err != nil {
	log.Fatalln(err)
}
srfax.PP(resp) 
```

Output:

```json
{
  "Status": "Success",
  "Result": [
    {
      "FileName": "20180220203333-1572-1_1|383726044",
      "ReceiveStatus": "Ok",
      "Date": "Feb 20/18 10:33 PM",
      "CallerID": "6476892276",
      "RemoteID": "",
      "ViewedStatus": "N",
      "EpochTime": 1519187613,
      "Pages": 1,
      "Size": 28556
    }
  ]
}
```
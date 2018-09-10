See the official [Get_Fax_Inbox](https://www.srfax.com/api-page/get_fax_inbox/) docs for more info.

***

```go
resp, err := client.GetFaxInbox()
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp) // pretty print the output
```

- On a brand new account, no usage, output would be:

```json
{
  "Status": "Success",
  "Result": []
}
```

- Once you start using the service and receive a few faxes the output will be:

NOTE: UserID and UserFaxNumber will always be returned in the `*Inbox` struct, to actually populate those values one must set `IncludeSubUsers` to `Y` with options (see further down for examples using options).

```json
{
  "Status": "Success",
  "Result": [
    {
      "FileName": "20180318202314-2472-1_1|389091786",
      "ReceiveStatus": "Ok",
      "Date": "Mar 18/18 10:23 PM",
      "CallerID": "6476892276",
      "RemoteID": "",
      "ViewedStatus": "N",
      "UserID": "",
      "UserFaxNumber": "",
      "EpochTime": 1521429794,
      "Pages": 1,
      "Size": 28628
    },
    {
      "FileName": "20180318192846-5440-6_1|389090532",
      "ReceiveStatus": "Ok",
      "Date": "Mar 18/18 09:28 PM",
      "CallerID": "6476892276",
      "RemoteID": "6476892276",
      "ViewedStatus": "N",
      "UserID": "",
      "UserFaxNumber": "",
      "EpochTime": 1521426526,
      "Pages": 1,
      "Size": 16806
    }
  ]
}
```

***

This methods accepts options via `InboxOptions`, example:

```go
opts := srfax.InboxOptions{
	Period:          "RANGE",      // ALL(default)|RANGE
	StartDate:       "20170101",   // YYYYMMDD
	EndDate:         "20190101",   // YYYYMMDD
	ViewedStatus:    srfax.Unread, // ALL(default)|UNREAD|READ
	IncludeSubUsers: "Y",          // Y to include all usage by sub users of the account
}
```

To get all unread inbox items for a single day:

```go
opts := srfax.InboxOptions{
	Period:       "RANGE",
	StartDate:    "20180318",
	EndDate:      "20180318",
	ViewedStatus: srfax.Unread,
}
resp, err := client.GetFaxInbox(opts)
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp) // pretty print the output
```

Output:

```json
{
  "Status": "Success",
  "Result": [
    {
      "FileName": "20180318194149-4508-12_1|389090922",
      "ReceiveStatus": "Ok",
      "Date": "Mar 18/18 09:41 PM",
      "EpochTime": 1521427309,
      "CallerID": "6476892276",
      "RemoteID": "6476892276",
      "Pages": "1",
      "Size": "16794",
      "ViewedStatus": "N"
    },
    {
      "FileName": "20180318192846-5440-6_1|389090532",
      "ReceiveStatus": "Ok",
      "Date": "Mar 18/18 09:28 PM",
      "EpochTime": 1521426526,
      "CallerID": "6476892276",
      "RemoteID": "6476892276",
      "Pages": "1",
      "Size": "16806",
      "ViewedStatus": "N"
    }
  ]
}
```
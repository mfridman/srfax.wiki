See the official [Get_Fax_Usage](https://www.srfax.com/api-page/get_fax_inbox/) docs for more info.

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
See the official [Get_Fax_Usage](https://www.srfax.com/api-page/get_fax_outbox/) docs for more info.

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
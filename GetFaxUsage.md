See the official [Get_Fax_Usage](https://www.srfax.com/api-page/get_fax_usage/) docs for more info.

***

```go
resp, err := client.GetFaxUsage()
if err != nil {
	log.Fatalln(err)
}
srfax.PP(resp)
```

Optional, this method accepts options via `FaxUsageOptions`:

```go
opts := srfax.FaxUsageOptions{
	Period:          "RANGE",    // ALL|RANGE
	StartDate:       "20170101", // YYYYMMDD
	EndDate:         "20171231", // YYYYMMDD
	IncludeSubUsers: "Y",        // "Y" will include all usage by sub users of the account
}
```

On a brand new account, no usage, the response will be:

```json
{
  "Status": "Success",
  "Result": []
}
```

Once you start using the service it'll look something like this:

```json
{
  "Status": "Success",
  "Result": [
    {
      "Period": "ALL",
      "ClientName": "Michael Fridman",
      "BillingNumber": "mf192@icloud.com",
      "UserID": 00001,
      "SubUserID": 0,
      "NumberOfFaxes": 3,
      "NumberOfPages": 3
    },
    {
      "Period": "ALL",
      "ClientName": "Michael Fridman",
      "BillingNumber": "6476892276",
      "UserID": 00001,
      "SubUserID": 0,
      "NumberOfFaxes": 3,
      "NumberOfPages": 3
    }
  ]
}
```
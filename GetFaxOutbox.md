See the official [Get_Fax_Outbox](https://www.srfax.com/api-page/get_fax_outbox/) docs for more info.

***

This methods accepts options via `OutboxOptions`. These are optional and can be omitted.

```go
opts := srfax.OutboxOptions{
	Period:          "RANGE",    // ALL|RANGE (defaults to ALL)
	StartDate:       "20170101", // YYYYMMDD
	EndDate:         "20171231", // YYYYMMDD
	IncludeSubUsers: "Y",        // "Y" will include all usage by sub users of the account
}

resp, err := client.GetFaxOutbox(opts)
if err != nil {
	log.Fatal(err)
}

srfax.PP(resp) // pretty print the output
```

Output:

- On a brand new account, no usage, the response from `client.GetFaxOutbox()` will be:

```json
{
  "Status": "Success",
  "Result": []
}
```

- Once you start using the service and send a few faxes the output will be:

```json
{
  "Status": "Success",
  "Result": [
    {
      "FileName": "20180318202309_44|389091764",
      "SentStatus": "Sent",
      "DateQueued": "Mar 18/18 10:23 PM",
      "DateSent": "Mar 18/18 10:23 PM",
      "EpochTime": "1521429789",
      "ToFaxNumber": "16476892276",
      "Pages": 1,
      "Duration": 1,
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": "",
      "Subject": "",
      "Size": 28710,
      "SubmittedFiles": "sample.pdf",
      "UserID": "92126",
      "UserFaxNumber": "6476892276"
    },
    {
      "FileName": "20180318193724_53|389090790",
      "SentStatus": "Sent",
      "DateQueued": "Mar 18/18 09:37 PM",
      "DateSent": "Mar 18/18 09:37 PM",
      "EpochTime": "1521427044",
      "ToFaxNumber": "16476892276",
      "Pages": 1,
      "Duration": 1,
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": "",
      "Subject": "",
      "Size": 28730,
      "SubmittedFiles": " ",
      "UserID": "92126",
      "UserFaxNumber": "6476892276"
    }
  ]
}
```
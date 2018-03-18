See the official [Stop_Fax](https://www.srfax.com/api-page/stop_fax/) docs for more info.

***

Note, it's not possible to run a QueueFax operation and then immediately a StopFax operation. Doing so will return an error. There is a delay when the job is queued and when it's available for cancellation, but before it's already sent.

Too early error: `Failed: File not found`

Too late error:  `Failed: Fax transmission completed`

```go
resp, err := client.StopFax(389080548)
if err != nil {
	log.Fatalln(err)
}
srfax.PP(resp)
```

```json
{
  "Status": "Success",
  "Result": "Fax Cancelled"
}
```
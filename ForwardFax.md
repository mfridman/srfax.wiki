See the official [Forward_Fax](https://www.srfax.com/api-page/forward_fax/) docs for more info.

***

Example below forwards an inbox item with job id 383726044 to the specified number. If supplying more than one fax number the FaxType must be "BROADCAST", otherwise will get error: `Failed: Invalid Fax Number /`.

```go
cfg := srfax.ForwardCfg{
	FaxDetailsID: "383726044",                            // Either FaxFileName or FaxDetailsID must be supplied
	Direction:    "IN",                                   // "IN" or "OUT" for inbound or outbound
	CallerID:     6476892276,                             // sender's fax number (must be 10 digits)
	SenderEmail:  "mf192@icloud.com",                     // sender's email address
	FaxType:      "BROADCAST",                            // "SINGLE" or "BROADCAST"
	ToFaxNumber:  []string{"16476892276", "16476892276"}, // slice of string where each string must be an 11 digit number
}

resp, err := client.ForwardFax(cfg)
if err != nil {
	log.Fatalln(err)
}
srfax.PP(resp)
```

Output:

```json
{
  "Status": "Success",
  "Result": "389090860"
}
```